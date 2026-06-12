# Research: sources/linux/sound/usb/usx2y/usbus428ctldefs.h

## Purpose
This header defines the shared-memory control protocol for the TASCAM US-428 control surface within the legacy US-X2Y driver. It names control bytes, transport button bits, outgoing command shapes, and the mmap shared-memory layout used between kernel and userspace.

## Important APIs/Data Structures
`enum E_IN84` names offsets for faders, transport, modifiers, switches, and wheels. `struct us428_ctls` represents one control snapshot. `struct us428_p4out` carries outgoing volume or light commands. `struct us428ctls_sharedmem` contains circular buffers for input snapshots and outgoing pipe-4 commands.

## Control Flow
The header has no executable flow. At runtime, interrupt pipe 4 fills `ctl_snapshot` entries and advances `ctl_snapshot_last`; userspace reads snapshots through hwdep mmap/poll and can enqueue `p4out` commands that the interrupt handler sends back over endpoint 4.

## Dependencies
It depends on `PAGE_ALIGN` being available at inclusion sites for `US428_SHAREDMEM_PAGES`. It is included by `usbusx2y.h`, which is used across legacy US-X2Y files.

## Integration Points
`usX2Yhwdep.c` allocates and mmaps this shared memory. `usbusx2y.c` updates snapshots and sends outgoing light/volume commands. Userspace tools depend on the exact structure layout.

## Risks
The structures are effectively ABI for mmap userspace and cannot be changed casually. There is limited synchronization around shared indices. A FIXME in the sender path notes that if more than one outgoing command is new, one can be lost.

## Test/Build Signals
Build checks include all structure references from legacy files. Runtime validation requires US-428 control movement snapshots, poll wakeups, light/volume command delivery, mmap size correctness, and compatibility with existing userspace controller tools.
