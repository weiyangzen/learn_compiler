# Research: sources/linux/drivers/hwtracing/intel_th/debug.h

## Purpose
`debug.h` abstracts optional Intel TH debugfs support. It gives the core the same call sites whether debug support is compiled in or not.

## Important APIs/data structures
- When `CONFIG_INTEL_TH_DEBUG` is enabled, it declares `extern struct dentry *intel_th_dbg` plus `intel_th_debug_init()` and `intel_th_debug_done()`.
- When the config is disabled, it provides static inline no-op versions of the init and cleanup functions.

## Control flow
The header itself has no runtime control flow. Its compile-time branch decides whether `core.c` calls real debugfs setup/teardown or empty inline functions.

## Dependencies
The enabled branch assumes Linux `struct dentry` is available through included debugfs users. It is paired with `debug.c`, which provides the definitions.

## Integration points
`core.c` includes this header during Intel TH bus initialization and exit. Any future Intel TH component that needs a shared debugfs root can include this header and use `intel_th_dbg` under the same config guard.

## Risks
The header intentionally avoids declaring `intel_th_dbg` when debugging is disabled, so users must not reference that symbol without matching `CONFIG_INTEL_TH_DEBUG` protection. The no-op fallback means missing debugfs support is silent.

## Test/build signals
Build both `CONFIG_INTEL_TH_DEBUG=y` and disabled variants. The enabled build should link against `debug.c`; the disabled build should compile all callers without an unresolved symbol and without requiring debugfs behavior.
