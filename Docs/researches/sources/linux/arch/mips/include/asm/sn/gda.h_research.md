# Research: sources/linux/arch/mips/include/asm/sn/gda.h

## Purpose
This header defines the SGI SN Global Data Area (GDA), the shared PROM/SYMMON/kernel communication block that carries partition and handler metadata.

## Important APIs/Data Structures
The main data structure is `gda_t`, which stores a magic, version, master CPU identifier, PROM request field, virtual dipswitches, hooked exception-handler pointers, partition id, symbol-table pointers, a replicated-kernel mask pointer, padding, and a NASID table for all nodes. The header also defines fixed field offsets for assembly consumers, `GDA_VERSION`, the `GDA` accessor macro, `PART_GDA_VERSION`, and PROM request encodings such as `PROMOP_HALT`, `PROMOP_RESTART`, `PROMOP_REBOOT`, and option flags like `PROMOP_SKIP_DIAGS`.

## Control Flow
The file itself does not execute, but it encodes the control protocol between the kernel and PROM. The kernel can write command values into the PROM request register/field, while consumers can read version and partition information to decide whether GDA contents are trustworthy. The `GDA` macro resolves the structure address from the local NASID at runtime.

## Dependencies
It includes `asm/sn/addrs.h` and relies on address macros such as `GDA_ADDR(get_nasid())`, node-count limits like `MAX_NUMNODES`, and the `PI_ERR_STACK_ADDR_A` constant used as `PROMOP_REG`. It also depends on `nasid_t` from the wider SN type system.

## Integration Points
PROM communication, partition discovery, debugger symbol exposure, and exception-hook installation all integrate through this structure. Other SGI SN boot headers in this subset, especially `kldir.h` and `sn0/kldir.h`, help locate the GDA physically.

## Risks
The GDA is effectively a firmware ABI. Field layout and versioning are critical because PROM, SYMMON, and the kernel all share it. The command-value encoding is also safety-sensitive: writing the wrong `PROMOP_*` value could request halt, reboot, or powerdown rather than a benign action.

## Test/Build Signals
Build signal: successful compilation of SGI SN boot and PROM-integration code using the structure and command macros. Runtime signals are correct partition detection, valid GDA version checks, and successful kernel-to-PROM command handoff during restart, reboot, or diagnostic-control paths.
