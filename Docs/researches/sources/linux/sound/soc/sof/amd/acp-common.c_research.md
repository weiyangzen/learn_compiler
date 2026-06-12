# Research: sources/linux/sound/soc/sof/amd/acp-common.c

## Purpose
Provides AMD ACP common SOF DSP operations, firmware panic/IPC dump helpers, and machine-driver selection shared by ACP generations.

## Important APIs/Data Structures
Exports `sof_acp_common_ops`, `amd_sof_ipc_dump()`, `amd_sof_dump()`, and `amd_sof_machine_select()`. It uses `struct scratch_ipc_conf`, `struct sof_amd_acp_desc`, `struct acp_dev_data`, and Xtensa oops structures.

## Control Flow
Panic dumping reads status and Xtensa exception data from ACP scratch mailbox regions, then calls `sof_print_oops_and_stack()`. Machine selection first checks ACPI machine tables, then optional SoundWire link matching. `sof_acp_common_ops` wires ACP probe/remove, loader, IPC, PCM, trace, PM, debug, and client probe callbacks into SOF core.

## Dependencies
Depends on SOF private/audio ops, ACP register definitions, ASoC ACPI machine matching, optional SoundWire AMD helpers, and Xtensa architecture dump support.

## Integration Points
Per-chip ops files copy this ops table and only install chip-specific DAIs or quirks.

## Risks
Mailbox offsets depend on firmware-populated debug windows; panic data before `FW_READY` has a fallback path but remains layout-sensitive.

## Test/Build Signals
Namespace exports are consumed by AMD platform modules. Runtime signals include selected topology/firmware names and dump output on IPC timeout or panic.
