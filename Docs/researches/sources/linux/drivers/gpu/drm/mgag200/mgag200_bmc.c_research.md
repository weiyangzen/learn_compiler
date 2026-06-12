# Research: sources/linux/drivers/gpu/drm/mgag200/mgag200_bmc.c

## Purpose
`mgag200_bmc.c` coordinates scanout handoff with a remote BMC before and after modesets. It uses DAC general-purpose and spare registers to notify the BMC, mask scan requests, wait for safe scanout windows, and release/reset remote scanout afterward.

## Important APIs/Data Structures
- Public functions: `mgag200_bmc_stop_scanout()` and `mgag200_bmc_start_scanout()`.
- Key DAC registers: `MGA1064_GEN_IO_CTL`, `MGA1064_GEN_IO_DATA`, `MGA1064_SPAREREG`, and `MGA1064_REMHEADCTL2`.
- Polling uses `read_poll_timeout()` and `RREG_DAC` to observe remote hsync/vsync status bits.

## Control Flow
Stopping scanout makes the misc GPIO line an output, drives it high to signal an upcoming mode change, masks further scan requests through `XSPAREREG<7>`, waits for remote hsync inactive, and then waits for end-of-frame vsync if the BMC was actively scanning. Starting scanout pulses remote-head reset level 2, clears the scan-request mask, and drives the misc GPIO line low.

## Dependencies
The code depends on register access macros from `mgag200_drv.h` and DAC register definitions from `mgag200_reg.h`. It uses delay and iopoll helpers from the Linux kernel. Callers are expected to hold the appropriate modeset/MMIO synchronization provided by the encoder and atomic commit path.

## Integration Points
`mgag200_vga_bmc.c` calls these helpers from encoder atomic disable/enable when `mdev->info->sync_bmc` is true. Device-info tables in variant files decide which hardware requires BMC synchronization.

## Risks
- Timeouts are tolerated by returning from stop or ignoring the second poll result, so unsafe BMC scanout races can still occur on unresponsive hardware.
- The protocol uses undocumented/magic DAC bits and is sensitive to register ordering.
- These helpers assume they are called around modeset transitions, not arbitrary concurrent DDC or register operations.

## Test/Build Signals
Compile coverage requires BMC helpers to link into `mgag200_vga_bmc.o`. Runtime signals include stable modesets on BMC-synchronized variants, no visible tearing during BMC handoff, and no excessive 300 ms polling stalls.
