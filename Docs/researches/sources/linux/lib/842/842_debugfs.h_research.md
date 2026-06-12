# Research: sources/linux/lib/842/842_debugfs.h

## Purpose
This header provides optional debugfs accounting for the software 842 compressor and decompressor modules. It exposes per-template counters so developers can observe which 842 templates are emitted or consumed at runtime.

## Important APIs and data structures
The header defines the read-only module parameter `template_counts`, stored in `sw842_template_counts`. It also defines static atomic counters for normal templates, repeat templates, zero templates, short-data templates, and end templates.

`sw842_debugfs_create()` creates a root debugfs directory named by the including file's `MODULE_NAME` and populates `template_00` through the template array size plus named special-template files. `sw842_debugfs_remove()` recursively removes the directory.

## Control flow
The compressor and decompressor each include this header after defining `MODULE_NAME`. Their module init functions call `sw842_debugfs_create()` only when `template_counts` is set, and their exit functions call `sw842_debugfs_remove()` under the same condition. The actual template accounting is performed in the C files by `atomic_inc()` calls guarded by `sw842_template_counts`.

## Dependencies
The header depends on `linux/debugfs.h`, module-parameter support, atomic counters, and `OPS_MAX` from `842.h`. Its static definitions are intentionally per-translation-unit, so the compressor and decompressor get separate counters and debugfs roots.

## Integration points
It is included by `842_compress.c` and `842_decompress.c`. The `MODULE_NAME` macro must be defined before inclusion; otherwise the debugfs root name would not compile. The files exposed under debugfs are useful for comparing compressor template choice with decompressor template replay.

## Risks
Because this is a header with static objects and functions, including it in another 842 translation unit would create another independent parameter and counter set. The helper does not check individual `debugfs_create_atomic_t()` failures, which is typical for debugfs but means partial debug views are possible. If `debugfs_initialized()` is false, create returns `-ENODEV`; callers currently ignore that return.

## Test/build signals
The header is compiled indirectly when `CONFIG_842_COMPRESS` or `CONFIG_842_DECOMPRESS` builds their modules. Runtime signal is the presence of a `MODULE_NAME` debugfs directory and incrementing counter files when the module is loaded with `template_counts=1`.
