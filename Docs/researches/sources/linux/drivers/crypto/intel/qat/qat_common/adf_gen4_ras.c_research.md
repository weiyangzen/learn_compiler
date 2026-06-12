# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_gen4_ras.c

## Purpose
This file implements generation-4 RAS enable/disable logic and the interrupt-time error decoder for correctable, uncorrectable, and fatal hardware faults across AE, RI/TI, SSM, ARAM, and related datapaths.

## Important APIs/Data Structures
- Setup/teardown helpers: `adf_gen4_enable_ras()` and `adf_gen4_disable_ras()`.
- Interrupt fanout: `adf_gen4_handle_interrupt()`, which dispatches `ERRSOU0` through `ERRSOU3`.
- Numerous local handlers for specific sources, such as `adf_handle_ri_mem_par_err()`, `adf_handle_ssmcpppar_err()`, `adf_handle_cpp_cfc_err()`, and `adf_handle_aramuerr()`.
- Counter integration through `ADF_RAS_ERR_CTR_INC(accel_dev->ras_errors, ...)`.

## Control Flow
Enable path programs PMISC and ARAM registers to unmask or arm logging for each error domain. Disable path reverses that, often restoring mask values from `GET_ERR_MASK(accel_dev)`. Interrupt handling reads each `ERRSOU` register in turn and calls the corresponding processing function. Each processor reads a more specific status/log CSR, masks it to known bits, logs the event, increments a categorized counter (`CORR`, `UNCORR`, or `FATAL`), clears the hardware status, and sometimes returns `true` to request a device reset. `adf_gen4_handle_interrupt()` ORs those reset requests across the handled sources and returns whether any recognized RAS interrupt was processed.

## Dependencies
The file depends on the large register and bit-mask catalog in `adf_gen4_ras.h`, generic CSR helpers from `adf_common_drv.h`, device-specific error masks from `GET_ERR_MASK(accel_dev)`, and sysfs RAS counter helpers.

## Integration Points
The exported initializer `adf_gen4_init_ras_ops()` populates the generation-specific `adf_ras_ops` table. This file also depends on ARAM and PMISC BAR accessors from the broader driver and uses the shared `ras_errors` accounting object on `adf_accel_dev`.

## Risks
This code is safety-critical and highly register-specific. Some handlers classify events as fatal and request reset, while others only log and clear; incorrect classification would either cause needless resets or let a damaged device continue. The file spans many disparate error domains, so stale bit definitions in the header would be hard to detect without hardware coverage.

## Test/Build Signals
The main build signal is that `adf_ras_ops` is fully populated. Runtime signals include proper incrementing of RAS counters, correct clearing of source registers, and coherent `reset_required` behavior when fatal paths such as RI fatal parity, SPP fatal command errors, or ARAM multiple uncorrectable errors occur.
