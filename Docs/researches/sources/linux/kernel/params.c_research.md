# Research: sources/linux/kernel/params.c

## Purpose
`params.c` implements kernel and module parameter parsing, standard parameter type operations, dynamically allocated string-parameter tracking, sysfs exposure under `/sys/module`, built-in module parameter registration, and module parameter teardown.

## Important APIs/Data Structures
- `parse_args()` tokenizes command lines and dispatches each parameter to `parse_one()`.
- `parameqn()`/`parameq()` compare names while treating dashes and underscores as equivalent.
- `struct kernel_param_ops` instances are defined for byte, short, int, uint, long, ulong, ullong, hexint, charp, bool, enable-only bool, inverse bool, bint, arrays, and strings.
- `struct kmalloced_param` tracks runtime-allocated `charp` values so they can be freed safely.
- Sysfs types include `struct param_attribute`, `struct module_param_attrs`, `module_kset`, and `module_ktype`.
- Public sysfs/lifetime APIs include `kernel_param_lock()`, `kernel_param_unlock()`, `module_param_sysfs_setup()`, `module_param_sysfs_remove()`, `lookup_or_create_module_kobject()`, and `module_destroy_params()`.

## Control Flow
`parse_args()` walks arguments with `next_arg()`, stops at `--`, calls `parse_one()`, and reports unknown, oversized, or invalid parameter values. `parse_one()` finds matching parameters by normalized name, enforces level bounds, handles no-argument requirements, locks the owning module or global built-in parameter lock, checks lockdown/unsafe flags, and invokes the parameter's `set` operation. Standard setters parse numeric types or bools, string setters copy or allocate memory, and array setters temporarily split comma-separated values in place. Sysfs setup allocates or grows a module parameter attribute group, wires show/store methods according to permissions, and registers the group. Built-in init first creates the `module` kset, then late init publishes built-in module versions and parameters.

## Dependencies
- Module and moduleparam infrastructure define `struct kernel_param`, parameter sections, and module kobjects.
- Sysfs/kobject infrastructure provides `/sys/module` exposure when `CONFIG_SYSFS` is enabled.
- Security lockdown can reject hardware parameter writes.
- Slab availability changes how early `charp` values are stored.
- `add_taint()` from panic/taint code records unsafe parameter use.

## Integration Points
- Early boot and module loading both call `parse_args()` over parameter tables.
- Sysfs users read/write parameter attributes through `param_attr_show()` and `param_attr_store()`.
- Built-in module parameters are discovered from `__start___param` to `__stop___param`.
- Module unload calls `module_destroy_params()` so parameter-specific free hooks run.

## Risks
- `param_array()` intentionally mutates the input string while parsing, so callers must pass mutable storage.
- Runtime writes rely on `kp->perm` and ops availability; DAC changes cannot make a read-only parameter writable.
- Unsafe parameters taint the kernel; hardware parameters may be blocked under lockdown.
- This source contains duplicate `STANDARD_PARAM_DEF(ulong, ...)` in the shown subset, which would cause duplicate symbol definitions in a normal build.

## Test/Build Signals
- Build should cover `CONFIG_SYSFS` and `CONFIG_MODULES` combinations.
- Parser tests should cover dash/underscore equivalence, no-arg bools, invalid numeric values, array min/max counts, `--` termination, and unknown-parameter callbacks.
- Sysfs tests should verify read/write permissions, module attribute cleanup, built-in parameter publication, string free paths, and lockdown rejection for hardware parameters.
