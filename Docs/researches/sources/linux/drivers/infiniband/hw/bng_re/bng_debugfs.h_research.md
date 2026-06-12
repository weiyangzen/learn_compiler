# Research: sources/linux/drivers/infiniband/hw/bng_re/bng_debugfs.h

## Purpose

This header declares the debugfs lifecycle API used by the `bng_re` driver. It separates debugfs setup/teardown declarations from the device lifecycle implementation.

## Important APIs/Data Structures

- `bng_re_debugfs_add_pdev(struct bng_re_dev *rdev)` creates per-device debugfs state.
- `bng_re_debugfs_rem_pdev(struct bng_re_dev *rdev)` removes per-device debugfs state.
- `bng_re_register_debugfs(void)` creates global debugfs state.
- `bng_re_unregister_debugfs(void)` removes global debugfs state.
- The declarations require `struct bng_re_dev` to be visible to including translation units.

## Control Flow

There is no runtime control flow in the header. It enables `bng_dev.c` to call debugfs hooks during module and device lifecycle transitions.

## Dependencies

The header depends on the surrounding `bng_re` type declarations being available before or alongside inclusion. It has a conventional include guard `__BNG_RE_DEBUGFS__`.

## Integration Points

The implementation lives in `bng_debugfs.c`, and the main caller is `bng_dev.c`. Build integration comes through `bng_debugfs.o` in the local Makefile.

## Risks

Because the header only forward-declares functions and not `struct bng_re_dev`, include ordering matters. Current users include `bng_re.h` before this header. A future source including this header alone would need a forward declaration or the full device header.

## Test/Build Signals

Compiler coverage verifies that all function declarations match `bng_debugfs.c` definitions and that callers include compatible `struct bng_re_dev` declarations. No standalone runtime test exists for this header.
