# Research: sources/linux/sound/pci/ctxfi/ctsrc.c

## Purpose
This file implements Sample Rate Converter and SRC Input Mapper resource managers for ctxfi. It wraps generic `struct rsc` operations with SRC-specific programming, allocation, interleave handling, and input mapping.

## Important APIs and Data Structures
Important structures come from `ctsrc.h`: `struct src`, `struct src_mgr`, `struct srcimp`, and `struct srcimp_mgr`. Public constructors/destructors are `src_mgr_create()`, `src_mgr_destroy()`, `srcimp_mgr_create()`, and `srcimp_mgr_destroy()`. Static operation tables `src_rsc_ops` and `srcimp_ops` provide resource methods.

## Control Flow
SRC allocation calls the generic resource manager for one or more contiguous resources, allocates `struct src` objects, initializes them, applies default configuration for MEMRD, MEMWR, or ARCRW, enables resources, and commits writes. SRC commit writes the master resource and, except for MEMWR, propagates relevant dirty state to conjugates. SRCIMP allocation reserves one mapper resource per MSR conjugate, allocates imapper entries, and supports `map()` and `unmap()` operations. Mapping constructs imapper entries from input output slots to SRC user indexes and inserts them into a shared mapper chain.

## Dependencies
The file depends on `ctsrc.h`, `cthardware.h`, `ctresource.c` APIs, `ctimap.c` APIs, Linux allocation, spinlocks, and hardware callbacks in `struct hw`.

## Integration Points
PCM/ATC preparation code requests SRC and SRCIMP resources for memory-to-ring, ring-to-memory, or ring-to-ring transport. `cthw20k2.c` supplies the hardware operations that actually write SRC registers and mapper RAM.

## Risks
The global `conj_mask` is set at manager creation from hardware and used during SRC commit; incorrect mask values affect conjugate programming. SRCIMP error cleanup uses loop index state after partial allocation, so boundary cases require care. Mapper chain operations rely on `imap_lock`; callers must not bypass manager APIs. Resource availability is fixed at 256 entries.

## Test and Build Signals
Build signals include successful ctxfi resource manager compilation. Runtime signals include successful PCM prepare/start for different rates and formats, stable map/unmap behavior, no leaked SRC/SRCIMP resources after hw_free, and correct capture/playback routing.
