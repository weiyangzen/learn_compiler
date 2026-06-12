# Research: sources/linux/arch/mips/include/asm/fw/fw.h

## Purpose
This header defines MIPS architecture-specific constants, types, and low-level interfaces. It acts as a firmware interface boundary used during boot, discovery, and firmware-mediated services.

## Important APIs/Data Structures
Exported entry points include `fw_init_cmdline()`, `fw_getcmdline()`, `fw_meminit()`, `fw_getenv()`, `fw_getenvl()`, `fw_init_early_console()`. The macro surface is anchored by `fw_argv`, `fw_envp`.

## Control Flow
The header itself does not own a full execution path; instead it declares entry points such as `fw_init_cmdline()`, `fw_getcmdline()`, `fw_meminit()`, `fw_getenv()`, `fw_getenvl()`, `fw_init_early_console()`, and surrounding architecture code supplies the sequencing.

## Dependencies
Direct dependencies are `asm/bootinfo.h`.

## Integration Points
Boot firmware adapters call into or decode the interfaces defined here during early machine initialization.

## Risks
Bitfield and address definitions are easy to misuse because most semantics are macro-encoded and not type-checked. Since implementations live elsewhere, declaration drift can cause subtle ABI or prototype mismatches.

## Test/Build Signals
The header is 31 lines long, which suggests how much low-level contract surface downstream builds need to parse. Compile failures in includers are the first signal for signature, type, or inline-logic regressions.
