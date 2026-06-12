# Research: sources/linux/sound/pci/ctxfi/ctsrc.h

## Purpose
This header defines ctxfi Sample Rate Converter and SRC Input Mapper resource abstractions.

## Important APIs and Data Structures
Constants define SRC states and sample formats. `enum SRCMODE` distinguishes MEMRD, MEMWR, and ARCRW. `struct src` embeds `struct rsc`, links interleaved resources, and stores mode/multiplicity. `struct src_mgr` exposes `get_src`, `put_src`, enable/disable, and commit callbacks. `struct srcimp` stores mapper resource indexes, imapper array, mapped bitmap, manager pointer, and ops. `struct srcimp_mgr` manages resources, mapper list, locks, and map add/delete callbacks.

## Control Flow
The header defines callback-driven control flow but no implementation. Managers are created through `src_mgr_create()` and `srcimp_mgr_create()` and then used through function pointers for allocation, release, mapping, and hardware commit.

## Dependencies
It includes `ctresource.h`, `ctimap.h`, Linux spinlock/list headers, and ALSA core declarations.

## Integration Points
`ctsrc.c` implements this contract. ATC and PCM setup layers use these managers for stream transport and input routing. Hardware callbacks are supplied by files such as `cthw20k2.c`.

## Risks
The API exposes mutable resource objects and operation tables; consumers must respect ownership and call `put_*` after use. MSR controls array sizes and conjugate loops, so invalid descriptors can cause incorrect mapping.

## Test and Build Signals
Compilation checks the shared type contract. Runtime signals include successful creation/destruction of managers and correct PCM stream setup across sample-rate modes.
