# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_gen6_ras.c

## Purpose
This file implements generation-6 RAS enable/disable logic and interrupt decoding. It covers AE, CPP, RI/TI, SSM, ATU, rate-limiting, VF, and PCIe/devhalt-related error sources, and it derives whether a reset is required from the device general-status register after processing interrupts.

## Important APIs/Data Structures
- Setup/teardown helpers: `adf_gen6_enable_ras()` and `adf_gen6_disable_ras()`.
- Interrupt processing layers: `adf_gen6_process_errsou0/1/2/3()`.
- Specific handlers such as `adf_handle_cpp_cmd_par_err()`, `adf_handle_ti_err()`, `adf_handle_ssm()`, `adf_handle_rlterror()`, and devhalt/TC-VC/VFLR handlers.
- `adf_gen6_is_reset_required()`: interprets `ADF_GEN6_GENSTS` fields to request reset on `DEVHALT` with `PFLR` reset type and logs when a cold reset is required.
- `adf_gen6_init_ras_ops()`: populates the generation-specific RAS ops table.

## Control Flow
Enable path unmasks major `ERRSOU` domains and arms local logging/control registers for AE, CPP, TI/RI, and SSM errors. Disable path masks them back. Interrupt handling reads each `ERRSOU` register and, if set, delegates to the corresponding processor. Each processor logs detected sub-errors, increments severity counters, clears source registers where applicable, and warns if the top-level `ERRSOU` bit remains set afterward. Unlike gen4, individual handlers do not directly return reset requests; after all sources are processed, `adf_gen6_is_reset_required()` examines the general status register to decide whether reset is needed.

## Dependencies
The file depends on `adf_gen6_ras.h` for the register catalog, generic driver helpers, and the shared sysfs RAS counter helpers. It also uses `FIELD_GET()` to decode `GENSTS`.

## Integration Points
The RAS ops table populated here is consumed by the generic interrupt/RAS handling path. The file also updates `accel_dev->ras_errors`, making it part of the shared error-accounting mechanism.

## Risks
Reset policy is split: handlers classify and count errors, but reset decision is deferred to `GENSTS`. If hardware status and logged errors diverge, software may under- or over-react. Several handlers treat conditions as fatal without explicit register clearing beyond the local status block. The file also relies on a large, generation-specific header not included in the work item list, so correctness here is tightly coupled to external constants.

## Test/Build Signals
The exported RAS ops initializer is the main build signal. Runtime validation includes severity-specific counter increments, clearing of subordinate status registers, warnings when top-level `ERRSOU` bits stay asserted, and proper `reset_required` signaling when `GENSTS` reports `DEVHALT`/`PFLR`.
