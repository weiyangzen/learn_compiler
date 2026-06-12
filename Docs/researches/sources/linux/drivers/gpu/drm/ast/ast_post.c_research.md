# Research: sources/linux/drivers/gpu/drm/ast/ast_post.c

## Purpose
`ast_post.c` provides low-level AST GPU POST helpers for accessing indirect MMIO windows, dispatching chip-generation-specific POST routines, and running memory-controller self-tests. It is part of the ASPEED DRM driver's early hardware initialization path.

## Important APIs/Data Structures
The public helpers are `ast_mindwm()` and `ast_moutdwm()`, wrapping `__ast_mindwm()` and `__ast_moutdwm()` around `struct ast_device`. `ast_post_gpu()` selects the proper POST implementation by `AST_GEN(ast)`. `mmc_test()` and `mmc_test_burst()` validate memory-controller behavior using register `0x1e6e0070` and a bounded `TIMEOUT`.

## Control Flow
Indirect reads/writes program a high address selector at `0xf004`, trigger access through `0xf000`, poll until the selector matches, then access the low offset below `0x10000`. `ast_post_gpu()` branches from newest to oldest generation, returning the first POST error. `mmc_test()` starts a test, polls pass/fail bits, clears the control register, and reports boolean success.

## Dependencies
The file depends on `ast_drv.h` for device/register helpers and generation macros, and `ast_post.h` for declarations. It also uses Linux delay/PCI headers and DRM print support, though this subset has no explicit logging.

## Integration Points
Generation-specific POST functions are implemented outside this file and called here. Memory test helpers are shared with POST code that validates DRAM setup.

## Risks
The indirect register polling loops in `__ast_mindwm()` and `__ast_moutdwm()` have no timeout, so a wedged selector could hang. `mmc_test()` has a timeout but uses a large busy loop and assumes exact status bit semantics.

## Test/Build Signals
Build coverage requires the AST DRM driver objects that provide `ast_2000_post()` through `ast_2600_post()`. Runtime signals are successful probe/POST, no memory-controller timeout, and no display initialization failure after generation dispatch.
