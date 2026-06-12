# Research: sources/linux/include/video/sstfb.h

## Purpose
This header defines constants, ioctls, DAC/PLL abstractions, and driver-private state for the 3dfx Voodoo SST framebuffer driver.

## Important APIs/Data Structures
Macro groups define debug logging, PCI/video enable bits, FBI register offsets, LFB modes, blitter registers, DAC registers, PLL limits, and default initialization values. `SSTFB_SET_VGAPASS` and `SSTFB_GET_VGAPASS` expose VGA passthrough ioctls. `struct pll_timing` holds PLL divisors, `struct dac_switch` abstracts DAC detection, PLL programming, and video-mode setting, `struct sst_spec` describes chip clocks, and `struct sstfb_par` stores timing-derived values, MMIO base, selected DAC switch, PCI device, revision, and passthrough state.

## Control Flow
Probe identifies the card and DAC, initializes FBI registers from defaults, computes PLL timing, configures LFB and video timings, and records state in `sstfb_par`. Mode-setting and acceleration paths wait on status/busy bits, program blitter or LFB registers, and DAC-specific functions set clocks and pixel format. Ioctl paths toggle or read VGA passthrough.

## Dependencies
The header assumes kernel `BIT`, fbdev, PCI, and ioctl type definitions are available from including code. It references `struct fb_info` and `struct pci_dev` and uses `__u32` in ioctl definitions.

## Integration Points
It integrates with PCI probing, fbdev mode setup, DAC-specific helper implementations, 2D BitBLT acceleration, and userspace VGA passthrough control. The `dac_switch` table is the major extension point for different DAC chips.

## Risks
Low-level register defaults can reset or disable video if applied out of sequence. The comment around `FBIINIT6_DEFAULT` warns that readback/writeback can trash DAC state. PLL timing must stay within `DAC_FREF` and `VCO_MAX`, and endian swizzle bits must match the CPU/bus path.

## Test/Build Signals
Build signals include successful compilation with fbdev/PCI/ioctl definitions. Runtime signals include correct DAC detection, stable programmed pixel clocks, valid blitter operations, expected VGA passthrough behavior, and no hangs while polling `STATUS_FBI_BUSY`.
