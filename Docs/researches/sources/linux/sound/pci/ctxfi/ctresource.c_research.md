# Research: sources/linux/sound/pci/ctxfi/ctresource.c

## Purpose
This file implements generic resource bitmap management and basic resource operations for ctxfi hardware resources.

## Important APIs and Data Structures
The public APIs are `rsc_init()`, `rsc_uninit()`, `rsc_mgr_init()`, `rsc_mgr_uninit()`, `mgr_get_resource()`, and `mgr_put_resource()`. `struct rsc` and `struct rsc_mgr` are defined in `ctresource.h`. The internal `rsc_generic_ops` supplies resource index, audio ring output slot, master, and next-conjugate operations.

## Control Flow
`mgr_get_resource()` checks availability and calls a bitmap scanner to find contiguous free bits. `mgr_put_resource()` clears a contiguous bitmap range. `rsc_init()` records resource identity, attaches generic ops, and obtains hardware control blocks for SRC or AMIXER resources. `rsc_uninit()` returns control blocks and clears the resource. `rsc_mgr_init()` allocates the bitmap and obtains manager control blocks for hardware-backed manager types; uninit releases them.

## Dependencies
The file depends on `ctresource.h`, `cthardware.h`, Linux allocation and error codes, and hardware callbacks for resource control-block allocation.

## Integration Points
SRC, SRCIMP, AMIXER, SUM, and DAIO managers build on this generic manager. Hardware-specific implementations such as `cthw20k2.c` supply control block allocation and commit callbacks.

## Risks
The bitmap allocator assumes callers provide valid sizes and serialize access. `put_resource()` does not validate that the released range was allocated. Conjugate slot math depends on `msr` values and `offset_in_audio_slot_block`; invalid resource type or sample-rate state can compute wrong ring slots.

## Test and Build Signals
Build signals include successful compilation of all resource managers. Runtime signals include no allocation failures under normal stream/mixer creation, correct release on teardown, and no duplicate resource allocation.
