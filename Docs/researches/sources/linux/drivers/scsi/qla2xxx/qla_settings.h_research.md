# Research: sources/linux/drivers/scsi/qla2xxx/qla_settings.h

## Purpose

`qla_settings.h` is a small configuration header for the `qla2xxx` Fibre Channel HBA driver. It provides retry and loop-wait constants used by OS/driver control paths and includes `qla_version.h` so the driver can consume the generated or centralized version definition.

The file is intentionally minimal: it defines adapter recovery timing limits and delegates version-string content to another header.

## Important APIs and Data Structures

- `MAX_RETRIES_OF_ISP_ABORT` is defined as `5`. The name documents the intended upper bound for retrying ISP abort/recovery attempts.
- `MAX_LOOP_TIMEOUT` is defined as `(60 * 5)`, a five-minute wait expressed in seconds. In the companion OS code, wait loops multiply this value by `HZ` to produce a jiffies deadline for HBA online/reset waits.
- `#include "qla_version.h"` imports the driver version macro used by module initialization and version reporting.
- There are no functions, structs, enums, or exported symbols in this header.

## Control Flow

This header has no runtime control flow. Its values participate in compile-time substitution wherever included:

- Recovery code can compare ISP abort retry counts against `MAX_RETRIES_OF_ISP_ABORT`.
- Wait paths can derive a five-minute timeout from `MAX_LOOP_TIMEOUT`.
- Module/version code can obtain the driver version via the included `qla_version.h`.

## Dependencies

- The only direct dependency is `qla_version.h`.
- Consumers depend on this header for stable recovery constants and version-header inclusion.
- The constants are plain preprocessor definitions, so they do not require kernel headers or type declarations.

## Integration Points

- `MAX_LOOP_TIMEOUT` integrates with HBA wait logic that polls DPC/reset state until an adapter is online, reset completion is observed, or the timeout expires.
- `MAX_RETRIES_OF_ISP_ABORT` documents and centralizes the driver retry limit for ISP abort recovery policy.
- `qla_version.h` integration lets OS/module code derive the version string without hard-coding it in this header.

## Risks

- Increasing `MAX_LOOP_TIMEOUT` can make SCSI error handling, driver unload, or reset recovery wait longer before failing. Decreasing it can create false recovery failures on slow hardware or firmware.
- Changing `MAX_RETRIES_OF_ISP_ABORT` changes the driver's tolerance for repeated ISP abort recovery. Too low can prematurely disable adapters; too high can extend failure recovery.
- The header has no include guard in the visible content. The current contents are idempotent macro definitions plus an include, but future non-idempotent additions would need protection.
- Because timing constants are macros, consumers may silently compile with changed behavior and no type checking.

## Test and Build Signals

- A normal kernel build of the `qla2xxx` driver should confirm that `qla_version.h` is reachable and that all users of these macros compile.
- Recovery-path tests should verify that HBA online/reset waits still match the intended five-minute upper bound.
- ISP abort/retry tests should confirm the retry limit remains aligned with expected adapter disable/recovery behavior.
- Version-reporting tests should confirm the module version string still resolves through the included version header.
