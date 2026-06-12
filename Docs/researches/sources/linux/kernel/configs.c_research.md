# Research: sources/linux/kernel/configs.c

## Purpose
This file embeds the compressed kernel build configuration into the kernel image or module and optionally exposes it as `/proc/config.gz`.

## Important APIs and Data Structures
The file defines an assembly block that emits `IKCFG_ST`, `kernel_config_data`, `kernel_config_data_end`, and `IKCFG_ED` in `.rodata`, including `kernel/config_data.gz` through `.incbin`. When `CONFIG_IKCONFIG_PROC` is enabled, it defines `ikconfig_read_current()`, `config_gz_proc_ops`, `ikconfig_init()`, and `ikconfig_cleanup()`.

## Control Flow
At build time, the assembler includes `kernel/config_data.gz` between marker strings used by extraction tooling. If proc exposure is enabled, module init creates `/proc/config.gz` with read and seek operations and sets the proc file size to the embedded data length. Reads call `simple_read_from_buffer()` over the embedded byte range. Module exit removes the proc entry.

## Dependencies
The file depends on the generated `kernel/config_data.gz` artifact, procfs, `simple_read_from_buffer()`, module init/exit infrastructure, and the external `scripts/extract-ikconfig` convention that scans for `IKCFG_ST` and `IKCFG_ED` markers.

## Integration Points
The embedded symbols allow tooling to extract the build config from a kernel image or module. `/proc/config.gz` provides runtime access when `CONFIG_IKCONFIG_PROC` is configured. The module metadata identifies the feature as the kernel configuration echo module.

## Risks
The build must generate `kernel/config_data.gz` before assembling this file. The marker names and ordering must remain compatible with extraction scripts. Proc file sizing and buffer bounds depend on correct symbol placement. Without `CONFIG_IKCONFIG_PROC`, the data is still embedded but no proc interface is registered.

## Test and Build Signals
Build signals include successful generation and inclusion of `kernel/config_data.gz`. Runtime tests should enable `CONFIG_IKCONFIG_PROC`, verify `/proc/config.gz` exists, compare its decompressed contents with the build `.config`, test module load/unload if built modular, and verify `scripts/extract-ikconfig` can locate the embedded markers.
