# Research: sources/linux/sound/soc/sof/intel/telemetry.c

## Purpose
This file decodes Intel IPC4 telemetry debug-slot data into SOF crash/oops and stack output. It is used when dumping DSP state after firmware exceptions or optional debug dumps.

## Important APIs/data structures
The exported function is `sof_ipc4_intel_dump_telemetry_state(struct snd_sof_dev *sdev, u32 flags)`. It reads `struct sof_ipc4_telemetry_slot_data`, `struct xtensa_arch_block`, and creates a flexible `struct sof_ipc_dsp_oops_xtensa` containing Xtensa exception registers and AR register values.

## Control flow
The function selects log level based on `SOF_DBG_DUMP_OPTIONAL`, locates the telemetry debug slot with `sof_ipc4_find_debug_slot_offset_by_type()`, reads telemetry metadata from the mailbox, validates the Xtensa separator, reads the architecture block, checks the SoC field and coredump header IDs, logs the toolchain, maps architecture registers into the SOF Xtensa oops layout, and calls `sof_oops()` plus `sof_stack()`. All temporary allocations are freed on exit paths.

## Dependencies
It depends on IPC4 debug-slot helpers, SOF mailbox IO, Xtensa coredump constants and structures, SOF oops/stack dump helpers, and the telemetry header defining `struct xtensa_arch_block`.

## Integration points
The function is exported in the Intel HDA common namespace for platform dump callbacks. It bridges firmware-provided IPC4 telemetry slots and the generic SOF crash-reporting path used by higher-level debug and exception handling.

## Risks
Telemetry parsing trusts layout offsets defined by firmware ABI; invalid separators, SoC values, or header IDs suppress dump output. Allocation failures silently stop deeper decoding. The function returns void, so callers cannot distinguish unavailable telemetry from malformed telemetry except through logs.

## Test/build signals
Build signals include availability of IPC4 telemetry and Xtensa definitions. Runtime signals include optional or error-level dump logs, valid toolchain messages, populated Xtensa oops register output, and stack dump output after firmware crashes on supported Intel IPC4 platforms.
