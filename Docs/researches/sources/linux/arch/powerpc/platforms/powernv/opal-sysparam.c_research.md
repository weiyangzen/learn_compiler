# Research: sources/linux/arch/powerpc/platforms/powernv/opal-sysparam.c

## Purpose
`opal-sysparam.c` exposes OPAL system parameters as sysfs files under `/sys/firmware/opal/sysparams`.

## Important APIs/Data Structures
- `struct param_attr`: per-parameter descriptor containing id, size, and `kobj_attribute`.
- `param_data_buf`: shared transfer buffer capped by `MAX_PARAM_DATA_LEN` and protected by `opal_sysparam_mutex`.
- `opal_get_sys_param()` and `opal_set_sys_param()`: async firmware wrappers using `opal_get_param()`/`opal_set_param()`.
- `sys_param_show()` and `sys_param_store()`: sysfs read/write adapters.

## Control Flow
- `opal_sys_param_init()` requires `opal_kobj` and `/ibm,opal/sysparams` with compatibility `ibm,opal-sysparams`.
- It creates the `sysparams` kobject, allocates the shared data buffer, reads arrays `param-name`, `param-id`, `param-len`, and `param-perm`, and then builds one sysfs file per parameter.
- Reads fetch parameter bytes into `param_data_buf` and copy them verbatim to userspace.
- Writes copy user bytes into the shared buffer, clamp to `MAX_PARAM_DATA_LEN`, and call `opal_set_sys_param()`.

## Dependencies
- OPAL async completion and parameter firmware APIs.
- Linux OF array/string parsing, sysfs/kobjects, mutexes, and allocation helpers.

## Integration Points
- Called from `opal_init()` once `/sys/firmware/opal` exists.
- Parameter definitions and permissions are firmware/device-tree defined rather than hard-coded in the kernel.

## Risks
- The shared transfer buffer means concurrent sysfs accesses are serialized globally.
- Parameter files expose raw binary payloads of fixed DT-described lengths; no textual formatting is provided.
- The code does not reject unsupported permission combinations beyond the low two bits, so malformed DT data can produce odd modes.

## Test/Build Signals
- Presence of `/sys/firmware/opal/sysparams/*` files is the primary runtime signal.
- Initialization logs explicit errors for missing DT properties or oversized parameters.
