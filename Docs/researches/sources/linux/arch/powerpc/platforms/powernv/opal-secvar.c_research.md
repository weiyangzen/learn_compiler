# Research: sources/linux/arch/powerpc/platforms/powernv/opal-secvar.c

## Purpose
`opal-secvar.c` connects the generic PowerPC secure-variable layer to OPAL secure-variable firmware services.

## Important APIs/Data Structures
- `opal_status_to_err()`: local mapping from OPAL status codes to Linux errno values tailored to secure-variable operations.
- `opal_get_variable()`, `opal_get_next_variable()`, `opal_set_variable()`: core secure-variable operations.
- `opal_secvar_format()` and `opal_secvar_max_size()`: metadata helpers sourced from the `ibm,secvar-backend` DT node.
- `struct secvar_operations opal_secvar_ops`: vtable registered with `set_secvar_ops()`.

## Control Flow
- `opal_secvar_init()` uses `platform_driver_probe()` for the `ibm,secvar-backend` compatible node.
- Probe verifies that `OPAL_SECVAR_GET`, `OPAL_SECVAR_GET_NEXT`, and `OPAL_SECVAR_ENQUEUE_UPDATE` tokens all exist.
- If supported, it installs `opal_secvar_ops` as the system secure-variable backend.
- Calls convert in/out lengths to big-endian where required by the firmware ABI.

## Dependencies
- OPAL secure-variable firmware APIs.
- Generic `asm/secvar.h` backend registration and secure-boot plumbing.
- DT metadata for format and maximum variable size.

## Integration Points
- Serves as the firmware backend beneath the architecture-independent secure-variable consumer APIs.
- `opal.c` creates the matching platform device during initialization.

## Risks
- The code assumes the backend node exists and is available when metadata helpers run.
- `opal_set_variable()` queues updates rather than guaranteeing immediate commit, so higher layers must understand deferred semantics.
- Status mapping is local to this file rather than using the broader `opal_error_code()` mapping.

## Test/Build Signals
- Initialized through `device_initcall(opal_secvar_init)`.
- Runtime signal is successful `set_secvar_ops()` with no `OPAL doesn't support secure variables` error.
