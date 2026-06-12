# Research: sources/linux/arch/powerpc/platforms/pseries/papr-sysparm.c

## Purpose
This file exposes PAPR system parameters to user space through `/dev/papr-sysparm`. It wraps the RTAS `ibm,get-system-parameter` and `ibm,set-system-parameter` calls, translating a fixed firmware work-area protocol into a misc-device ioctl interface.

## Important APIs/Data Structures
- `struct papr_sysparm_buf`: fixed-size big-endian length header plus value payload used for RTAS submission and return.
- `papr_sysparm_get()` / `papr_sysparm_set()`: core kernel helpers that allocate an RTAS work area, issue the RTAS call, map firmware status codes, and clamp returned lengths.
- `struct papr_sysparm_io_block`: user-facing ioctl payload copied in and out by `papr_sysparm_buf_from_user()` and `papr_sysparm_buf_to_user()`.
- `papr_sysparm_ops` and `papr_sysparm_dev`: misc-device registration objects.

## Control Flow
Initialization runs via `machine_device_initcall(pseries, papr_sysparm_init)`, which first checks that `RTAS_FN_IBM_GET_SYSTEM_PARAMETER` exists and then registers the misc device. Runtime flows through `papr_sysparm_ioctl()`, which dispatches `PAPR_SYSPARM_IOC_GET` and `PAPR_SYSPARM_IOC_SET`, copies user buffers into a kernel `papr_sysparm_buf`, calls the RTAS helper, and copies results back. The RTAS helpers loop on `rtas_busy_delay()`, translate known firmware return codes to Linux errno values, and free the temporary work area on all paths.

## Dependencies
It depends on RTAS function-token lookup, `rtas_call()`, and the shared RTAS work-area allocator from `asm/rtas-work-area.h`. It also depends on the PAPR sysparm UAPI and misc-device / uaccess infrastructure from the Linux core.

## Integration Points
The exported helpers are reusable by other pseries code that needs direct system-parameter access, while the misc device provides the stable user-space entry point. `setup.c` also consumes this subsystem indirectly through `papr_sysparm_get()` when parsing cooperative memory overcommit attributes.

## Risks
The interface trusts firmware-provided length metadata enough to copy the whole returned object before clamping, so correctness depends on the RTAS work-area bounds preventing overwrite. Error handling is mostly explicit, but unsupported or surprising RTAS status values collapse to `-EIO`, which can hide platform-specific distinctions. The set path is gated only by file mode and firmware authorization, so policy lives outside this file.

## Test/Build Signals
Build-time signals include `static_assert()` checks that user buffers match the expected PAPR maxima and the pseries-only `machine_device_initcall`. Runtime diagnostics are `WARN_ONCE()` for impossible lengths and `pr_err()` for unexpected RTAS return codes. There are no local tests here; validation is effectively boot-time registration plus ioctl exercise on pseries firmware that implements the service.
