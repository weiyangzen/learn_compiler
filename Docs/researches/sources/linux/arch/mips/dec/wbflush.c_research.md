# Research: sources/linux/arch/mips/dec/wbflush.c

## Purpose
- Selects and exports the machine-appropriate write-buffer flush routine for different DEC systems.

## Important APIs and Data Structures
- `__wbflush` is the exported function pointer chosen by `wbflush_setup()`.
- Concrete implementations are `wbflush_kn01()`, `wbflush_kn210()`, and `wbflush_mips()`.

## Control Flow
- `wbflush_setup()` switches on `mips_machtype` to choose between CP0-based, CP3-based, or uncached-read-based flush behavior.
- The selected function is then used through the exported `__wbflush` pointer.

## Dependencies
- Depends on machine-type detection, barrier helpers, and architecture-specific coprocessor semantics.

## Integration Points
- Invoked early from `dec/setup.c` so later low-level code can use a uniform flush hook.

## Risks
- Wrong machine classification here would use the wrong flushing primitive, potentially breaking device or memory ordering.

## Test/Build Signals
- Signal is stable low-level I/O behavior on the supported DEC machine classes rather than explicit logging.
