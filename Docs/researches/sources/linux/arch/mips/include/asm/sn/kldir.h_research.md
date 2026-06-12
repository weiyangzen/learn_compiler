# Research: sources/linux/arch/mips/include/asm/sn/kldir.h

## Purpose
This header defines the generic low-memory kernel-directory entry format used by SGI SN systems to locate important per-node data areas.

## Important APIs/Data Structures
The main structure is `kldir_ent_t`, whose fields capture entry validity (`magic`), offset from the start of node space, an optional pointer, byte size, repeat count, stride, and reserved bytes. The file also defines the directory magic, fixed field offsets for assembly consumers, entry size, and the maximum number of entries in the 0x400-byte directory space.

## Control Flow
There is no executable control flow. The directory format implies a lookup flow where firmware or the kernel scans the fixed-size array, checks the entry magic, and then interprets offset/count/stride to find data structures such as launch areas, GDA, or KLCONFIG blocks. Platform-specific entry-number definitions are layered in by including `asm/sn/sn0/kldir.h` on IP27.

## Dependencies
It is mostly standalone, but the C structure uses `u64`, `off_t`, and `size_t`, so it depends on those types being visible through prior includes in normal use. On IP27 builds it also depends on the platform-specific offset definitions in `asm/sn/sn0/kldir.h`.

## Integration Points
Boot code, firmware handoff, and SGI SN early initialization integrate through this structure because it is the index to other fixed memory regions. `asm/sn/addrs.h` and several SN boot headers in this subset conceptually rely on the directory to locate their data blocks.

## Risks
This is another firmware-facing layout contract. Entry size, field offsets, and magic must remain stable for both assembly and C consumers. A mismatched `count` or `stride` interpretation would mislocate repeated structures even if the base offset were correct.

## Test/Build Signals
Build signal: successful assembly/C compilation of early SGI SN boot code and directory walkers. Runtime signals are successful discovery of expected low-memory structures using the directory entries on each node.
