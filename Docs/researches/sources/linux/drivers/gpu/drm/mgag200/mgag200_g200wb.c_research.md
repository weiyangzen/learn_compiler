# Research: sources/linux/drivers/gpu/drm/mgag200/mgag200_g200wb.c

## Purpose
`mgag200_g200wb.c` supports the G200WB variant and provides shared helpers reused by G200EW3. It initializes WB DAC/registers, computes and programs WB PIXPLLC values with lock retry logic, builds the BMC-synchronized KMS pipeline, and exposes the WB constructor.

## Important APIs/Data Structures
- Public functions: `mgag200_g200wb_init_registers()`, `mgag200_g200wb_pixpllc_atomic_update()`, and `mgag200_g200wb_device_create()`.
- Private PLL check: `mgag200_g200wb_pixpllc_atomic_check()`.
- Device info: max 1280x1024, bandwidth cap 31877 MiB/sec, `sync_bmc=true`, I2C bits data 0/clock 1.
- Device funcs install WB PLL check/update callbacks.

## Control Flow
The constructor writes PCI options `0x41049120/0x0000b000`, preinitializes resources, installs WB info/functions, initializes registers, probes VRAM, initializes mode config, builds primary plane/CRTC/BMC VGA output, resets mode config, and starts polling.

PLL check searches post/input/feedback divisors against a 48 MHz reference and 150 to 550 MHz VCO range. PLL update selects MGA clocking, retries up to 33 times, optionally nudges CRTC register `0x1e`, disables pixel and remote-head clocks, selects PLL set C, resets/powers the PLL, writes WB PLL registers, selects PLL output for pixel and remote head, clears dotclock rate, re-enables clocks, and observes `MGAREG_VCOUNT` for lock.

## Dependencies
The file depends on delay helpers, common mgag200 mode/output helpers, BMC synchronization, DRM atomic/KMS helpers, and register definitions. EW3 depends on the exported init and PLL update helpers.

## Integration Points
`mgag200_drv.c` dispatches G200_WB to this constructor. BMC VGA output uses `sync_bmc=true` for stop/start handoff. EW3 reuses WB register init and PLL update.

## Risks
- PLL lock detection is based on VCOUNT progress rather than an explicit lock status.
- BMC synchronization can add timeout delays and requires correct remote-head clock handling.
- WB has stricter max resolution and bandwidth limits than many variants.
- Shared helper changes can affect EW3.

## Test/Build Signals
Build signals include WB constructor and exported helpers resolving, including EW3 references. Runtime signals include successful G200WB probe, safe BMC-synchronized modesets, valid modes no larger than 1280x1024, and stable PLL lock.
