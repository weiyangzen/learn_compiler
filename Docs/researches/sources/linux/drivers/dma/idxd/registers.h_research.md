# Research: sources/linux/drivers/dma/idxd/registers.h

## Purpose
This header is the hardware contract for the IDXD driver family. It defines PCI IDs, MMIO register offsets, command codes, interrupt-cause bits, capability and configuration register layouts, work-queue and group configuration formats, perfmon layouts, and event-log entry structures for both DSA and IAA devices.

## Important APIs/Data Structures
- Device identity and version constants: PCI IDs, `DEVICE_VERSION_1/2/3`, BAR indices, and version extractors.
- Core capability and control unions: `gen_cap_reg`, `wq_cap_reg`, `group_cap_reg`, `engine_cap_reg`, `gencfg_reg`, `genctrl_reg`, `gensts_reg`, `cmdsts_reg`, and `sw_err_reg`.
- Device command ABI: `enum idxd_cmd` and `enum idxd_cmdsts_err`.
- Work-queue and group configuration layouts: `struct grpcfg`, `union group_flags`, and `union wqcfg`, plus helper macros like `WQCFG_OFFSET()` and `GRPWQCFG_OFFSET()`.
- Perfmon layouts: `union idxd_perfcap`, `union idxd_evntcap`, `struct idxd_cntrcap`, `union idxd_cntrcfg`, `union event_cfg`, and `union filter_cfg`.
- Event-log layouts: `union evlcfg_reg`, `union evl_status_reg`, `struct __evl_entry`, `struct dsa_evl_entry`, and `struct iax_evl_entry`.
- Miscellaneous capability blocks: `iaa_cap_reg`, `dsacap0/1/2_reg`, `opcap`, and `msix_perm`.

## Control Flow
- This header has no executable control flow, but it defines the state machine observed by the rest of the driver:
- Device code reads capability unions to determine whether configuration, perfmon, event-log, batch, ATS/PRS, read-buffer, and IAA/DSA-specific features are available.
- Command submission code writes `IDXD_CMD_OFFSET` values using `enum idxd_cmd` and waits on status decoding via `cmdsts_reg` and `enum idxd_cmdsts_err`.
- Sysfs configuration code translates userspace settings into `wqcfg` and `grpcfg` field values and visibility gating based on capability bits.
- IRQ and fault code decode `INTCAUSE`, `GENSTATS`, `SWERR`, and event-log entries using the unions and structs defined here.
- Perfmon code depends on the perf capability and counter/filter register definitions to program and read PMU hardware.

## Dependencies
- Includes the public IDXD UAPI definitions and is consumed by essentially every IDXD source file.
- Assumes a kernel build when `__KERNEL__` is set so it can include the correct header variant for record layouts and opcode definitions.
- Relies on Linux bitfield conventions and host integer types matching the hardware register schema.

## Integration Points
- `irq.c` uses interrupt-cause bits, halt-state/status layouts, software error decoding, and event-log record structures from this header.
- `submit.c` and broader device-command paths use command enums, workqueue offsets, and capability-derived limits.
- `sysfs.c` exposes or mutates values that map directly onto `group_flags`, `wqcfg`, `opcap`, and top-level capability fields.
- `perfmon.c` and `perfmon.h` use the perf capability and register-offset portion of this header as their direct hardware ABI.

## Risks
- This file is a single point of truth for many hardware bit layouts. Any drift from silicon or UAPI definitions would produce subtle runtime corruption across the whole driver.
- Several structs and unions use packed bitfields whose exact layout is compiler- and endianness-sensitive; Linux on supported targets makes this viable, but maintenance changes must be careful.
- Offsets and stride macros embed arithmetic assumptions about table layout; misuse can lead to writes into the wrong MMIO window.

## Test/Build Signals
- Build signals are broad: nearly every IDXD compilation unit depends on these definitions, so breakage here has immediate compile-time impact.
- Runtime signals are indirect but pervasive: correct sysfs visibility, successful device commands, valid interrupt decoding, accurate PMU programming, and correct event-log parsing all validate this header.
