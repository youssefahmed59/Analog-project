# A two-stage CMOS OTA in 65 nm

[Complete design and layout report](./Analog%20Project%20-%20Complete%20Report.pdf) · [Final report](./Analog%20Project%20-%20Final%20Report.pdf)

Our first schematic had 67.24° of phase margin. Once we extracted the parasitics from the layout, it dropped to 52.32°, below our 60° target. The DC gain barely moved. That made the loop response the first place to look.

## What changed after layout

We designed the amplifier for a 200 fF load and a 1.2 V supply. Increasing the compensation capacitance helped recover stability, with a small reduction in unity-gain frequency.

| Simulation | DC gain | Differential unity-gain frequency | Phase margin |
| --- | ---: | ---: | ---: |
| Schematic | 61.50 dB | 1,159 MHz | 67.24° |
| First extraction | 61.15 dB | 1,105 MHz | 52.32° |
| Revised extraction | 61.20 dB | 1,062 MHz | 62.59° |

**Power was the remaining constraint.** The revised circuit drew 0.994 mW at a 0.6 V input, but reached 1.060 mW over the DC sweep. It met the 1 mW budget at the nominal point and exceeded it near the end of the swing.

The last page of the complete report compares all three runs. The preceding plots show how the extra capacitance also slowed the rising and falling edges.
