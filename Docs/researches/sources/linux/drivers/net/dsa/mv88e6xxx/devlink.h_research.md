# Research: sources/linux/drivers/net/dsa/mv88e6xxx/devlink.h

## Purpose
`devlink.h` is the public local header for mv88e6xxx devlink support. It declares setup, teardown, parameter, region, and information callbacks used by the main switch driver without exposing implementation details from `devlink.c`.

## Important APIs/data structures
The exported API consists of `mv88e6xxx_setup_devlink_params()`, `mv88e6xxx_teardown_devlink_params()`, `mv88e6xxx_setup_devlink_resources()`, `mv88e6xxx_devlink_param_get()`, `mv88e6xxx_devlink_param_set()`, global and port region setup/teardown functions, and `mv88e6xxx_devlink_info_get()`. It introduces no data structures and relies on DSA/devlink types such as `struct dsa_switch`, `struct devlink_param_gset_ctx`, `struct devlink_info_req`, and `struct netlink_ext_ack`.

## Control flow
The header itself has no runtime control flow. Its declarations define the call boundary: probe/setup code can register devlink params/resources/regions, DSA devlink callbacks can call get/set/info handlers, and teardown code can undo global or per-port region registration.

## Dependencies
The prototypes require the including translation unit to have visibility of DSA and devlink type declarations. The implementation depends on `chip.h`, `global1.h`, `global2.h`, and `port.h`, but this header deliberately does not include them.

## Integration points
This header is included by `devlink.c` and by the switch orchestration code that wires mv88e6xxx into DSA devlink. It separates the devlink module from chip setup logic, allowing the rest of the driver to call feature registration through a small stable interface.

## Risks
Because the header only declares functions, the main risk is API drift: setup/teardown ordering or callback signatures must stay consistent with DSA expectations and the implementation. Missing type includes in consumers can produce build failures if they do not already include DSA/devlink headers.

## Test/build signals
Build signals are successful compilation of all users of this header and no missing-prototype warnings for devlink functions. Runtime signals are covered by `devlink.c`: params, resources, regions, and info callbacks register and teardown cleanly through the declared APIs.
