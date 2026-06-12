# Research: sources/linux/drivers/scsi/sym53c8xx_2/sym_glue.h

## Purpose

`sym_glue.h` is the Linux-facing glue header for the Symbios/LSI 53C8xx driver. It adapts the OS-independent driver core to Linux kernel APIs by defining logging macros, memory barriers, endian/script conversion helpers, Linux-specific host/device private structures, and exported entry points shared between `sym_glue.c` and `sym_hipd.c`.

## Important APIs/Data Structures

- `SYM_CONF_TIMER_INTERVAL` defines the periodic driver timer cadence as roughly half a second.
- `MEMORY_READ_BARRIER()` and `MEMORY_WRITE_BARRIER()` map to `rmb()` and `wmb()` for DMA-visible queue ordering.
- `cpu_to_scr()` and `scr_to_cpu()` convert SCRIPTS words to and from little-endian script representation.
- `struct sym_slcb` stores Linux LUN-specific queue configuration: requested tags and SCSI-device queue depth.
- `struct sym_shcb` stores Linux host-specific state embedded in the HCB, including unit/name strings, `Scsi_Host`, mapped register/SRAM addresses, timer, and SCSI-bus settle timing.
- `struct sym_device` is the probe-time PCI/device descriptor used before the full HCB exists. It carries the `pci_dev`, BAR base addresses, mapped register/SRAM pointers, chip description, optional NVRAM, and host SCSI ID.
- `struct sym_data` is stored in `Scsi_Host.hostdata` and links Linux host state to `struct sym_hcb`, PCI error recovery completion state, and the PCI device.
- Inline helpers `sym_get_hcb()`, `sym_set_cam_status()`, `sym_get_cam_status()`, and `sym_set_cam_result_ok()` translate between Linux `scsi_cmnd` results and driver CCB state.
- Function declarations expose result/error completion, async bus reset notification, command setup/start, PCI bus error logging, and register dumping.

## Control Flow

This header does not implement a large runtime flow, but it defines the paths that the C files share. Linux entry points in `sym_glue.c` retrieve the HCB through `sym_get_hcb()`, queue commands, and call into `sym_hipd.c`; hardware-level completion paths in `sym_hipd.c` call back into `sym_set_cam_result_error()`, `sym_xpt_done()`, and `sym_xpt_async_bus_reset()` declared here. The inline result helpers are used at the final boundary where driver CCB status becomes Linux `scsi_cmnd.result` and residual count.

## Dependencies

The header depends on Linux kernel headers for completion, timers, interrupt handling, PCI, MMIO, and SCSI midlayer/SPI transport types. It includes local driver headers `sym53c8xx.h`, `sym_defs.h`, and `sym_misc.h`, then includes `sym_fw.h` and `sym_hipd.h` after defining Linux-specific structures needed by the lower-level driver code.

It intentionally rejects big-endian chip addressing mode with a preprocessor error, while still supporting big-endian CPUs through read/write helper aliases and little-endian script word conversion.

## Integration Points

`sym_glue.c` uses this header for all Linux adapter structures, module-facing helpers, and declarations. `sym_hipd.c` includes it before hardware code so the independent core can call Linux callbacks and use Linux memory allocation/barrier/logging wrappers. `sym_nvram.c`-style code is hinted by the comment that IO macros require a structure named `s` and are reused through `struct sym_device`.

The header also defines the OS-specific extension points for target/LUN/command/host private data. In this Linux build, target and command extensions are absent, while LUN and host extensions are enabled through `SYM_HAVE_SLCB` and `struct sym_shcb`.

## Risks

The helper `sym_get_cam_status()` returns `host_byte(cmd->result)` even though `sym_set_cam_status()` writes the host status into bits 16-23, so callers depend on Linux SCSI result encoding remaining compatible. Memory barrier macros are central to start/done queue correctness; weakening or removing them can produce DMA races that are hard to reproduce.

The struct definitions are ABI-like inside this driver because hardware-visible structures and SCRIPTS patching use offsets and bus addresses. Any change to included headers or private structures must be checked against the SCRIPTS-facing layout in `sym_hipd.c` and firmware setup code.

## Test/Build Signals

Build signals include successful compilation with the Linux SCSI and SPI transport headers, absence of the `SYM_CONF_CHIP_BIG_ENDIAN` error, and consistency with included `sym_fw.h`/`sym_hipd.h`. Runtime signals include correct command completion results, successful DMA queue operation on both endian CPU configurations supported by the macros, timer-driven settle handling, and no register/SCRIPTS address corruption during attach and command execution.
