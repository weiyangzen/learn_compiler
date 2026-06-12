# Research: sources/linux/drivers/gpu/drm/panfrost/panfrost_drv.h

## Purpose
This header exposes the `panfrost_transparent_hugepage` module option to other Panfrost source files. It is a narrow bridge between the top-level driver module parameter and GEM initialization.

## Important APIs/Data Structures
The only exported symbol declaration is `extern bool panfrost_transparent_hugepage;`, guarded by `__PANFROST_DRV_H__`. There are no structures or functions.

## Control Flow
The header itself has no control flow. When transparent hugepage support is compiled in, `panfrost_drv.c` defines the variable as a module parameter, and `panfrost_gem.c` reads it during `panfrost_gem_init()` to decide whether to create a dedicated hugepage mount.

## Dependencies
The header has no include dependencies beyond C boolean type visibility at the inclusion site. It depends semantically on `panfrost_drv.c` providing the definition when the option is referenced.

## Integration Points
`panfrost_gem.c` includes this file to check whether transparent hugepage use was disabled by module parameter. The variable is declared in the driver-level header rather than the GEM header because it is a module-wide policy knob.

## Risks
The declaration is unconditional, while the definition in `panfrost_drv.c` is inside `CONFIG_TRANSPARENT_HUGEPAGE`; current usage also checks `IS_ENABLED(CONFIG_TRANSPARENT_HUGEPAGE)`, but future users must avoid link errors when the config is off. Keeping this header tiny reduces coupling but provides no compile-time enforcement of that conditional definition.

## Test/Build Signals
Build both with and without `CONFIG_TRANSPARENT_HUGEPAGE` to ensure references remain valid. Runtime signal is that `transparent_hugepage=0` prevents Panfrost GEM from creating or using the dedicated hugepage mount.
