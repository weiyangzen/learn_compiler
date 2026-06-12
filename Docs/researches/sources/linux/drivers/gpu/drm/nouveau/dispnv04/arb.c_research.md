# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv04/arb.c

## Purpose

This file calculates legacy NV04/NV10/NV20 display FIFO arbitration values. The resulting burst and low-watermark settings are used to avoid scanout underruns and visual snow while framebuffer memory is accessed.

## Important APIs/Data Structures

- `struct nv_fifo_info` holds computed `lwm` and `burst` values.
- `struct nv_sim_state` models pixel, memory, and core clocks, bpp, memory latency/page-miss behavior, memory type/width, and dual-head state.
- `nv04_calc_arb()` implements TNT-era calculations.
- `nv10_calc_arb()` implements NV10-style latency/fill/drain calculations.
- `nouveau_calc_arb()` is the exported entry used by CRTC mode-base programming.

## Control Flow

`nouveau_calc_arb()` chooses the algorithm from the device family and chipset. Pre-Kelvin hardware calls `nv04_update_arb()`, which reads memory/core clocks, framebuffer configuration, and chipset-specific nForce memory details, then dispatches to NV04 or NV10 calculations. C51/C512 use fixed values. Other Kelvin-and-newer legacy devices use `nv20_update_arb()`, which returns a fixed 512-byte burst and watermark based on a 2048-byte FIFO.

## Dependencies

The file depends on Nouveau device family/chipset information, PCI config access for nForce memory clocks, NVIF MMIO reads for framebuffer config, and `nouveau_hw_get_clock()` from `hw.c`. Register constants come from `nouveau_reg.h` and display helpers from `hw.h`.

## Integration Points

`nv04_crtc_do_mode_set_base()` calls `nouveau_calc_arb()` with current mode clock and framebuffer bpp, then writes the results to CRTC FIFO registers. The calculations therefore affect every mode set and framebuffer base update on the NV04 display backend.

## Risks

The calculations encode empirical hardware behavior and chipset exceptions. Integer arithmetic can underflow or truncate if clocks or bpp are invalid. Incorrect memory width, latency, or dual-head detection can produce watermarks that look valid but cause underruns. Fixed chipset special cases are fragile for untested variants.

## Test/Build Signals

Build success confirms `nouveau_calc_arb()` is available to `crtc.c`. Runtime signals are stable scanout under memory load, no visible snow/tearing attributable to FIFO starvation, and correct behavior across single-head, dual-head, TNT, NV10, NV20, and C51/C512-class hardware.
