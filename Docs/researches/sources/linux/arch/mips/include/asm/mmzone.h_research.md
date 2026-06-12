# Research: sources/linux/arch/mips/include/asm/mmzone.h

## Purpose
This header wires MIPS into the Linux NUMA memory-zone framework and provides safe defaults for physical-address to node mappings when no platform-specific override exists.

## Important APIs/data structures
- Conditional inclusion of `<mmzone.h>` under `CONFIG_NUMA`.
- Default macros `pa_to_nid(addr)` and `nid_to_addrbase(nid)` returning `0` if not already defined.

## Control flow
Compile-time only:
1. NUMA builds include the generic zone header.
2. If the platform did not predefine node translation helpers, fallback macros map everything to node 0 / base 0.

## Dependencies
- Includes `<asm/page.h>`.
- Optionally depends on generic NUMA `mmzone.h`.

## Integration points
- Used by memory initialization and NUMA-aware allocation code.
- Platform-specific code may override `pa_to_nid` or `nid_to_addrbase` before including this header.

## Risks
- Fallbacks silently collapse the system to UMA semantics; that is safe only if the platform truly lacks NUMA distinctions.
- Misplaced override order can cause platform NUMA mappings to be ignored.

## Test/build signals
- Build signal is successful inclusion in both NUMA and non-NUMA builds.
- Runtime signals on NUMA hardware depend on platform overrides being active rather than these defaults.
