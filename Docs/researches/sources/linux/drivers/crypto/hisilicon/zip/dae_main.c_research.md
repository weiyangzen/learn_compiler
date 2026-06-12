# Research: sources/linux/drivers/crypto/hisilicon/zip/dae_main.c

## Purpose
This file adds DAE-specific initialization, algorithm advertisement, and error-management support to the HiSilicon ZIP driver family. DAE appears to be an optional accelerator block attached to newer ZIP-capable hardware.

## Important APIs/Data Structures
- `hisi_dae_set_user_domain()` initializes DAE memory by toggling the start register and polling for completion.
- `hisi_dae_set_alg()` appends DAE-provided algorithm names into the UACCE algorithm string, choosing a broader list on `QM_HW_V5`.
- `hisi_dae_hw_error_enable()` and `hisi_dae_hw_error_disable()` configure and mask DAE RAS/error reporting.
- `hisi_dae_get_err_result()` translates DAE hardware error status into the shared `enum acc_err_result` used by the queue-manager recovery flow.
- `hisi_dae_close_axi_master_ooo()` and `hisi_dae_open_axi_master_ooo()` manipulate DAE AXI ordering/shutdown behavior during recovery.
- `dae_hw_error[]` maps interrupt bits to human-readable log strings.

## Control Flow
- All public entry points first check `dae_is_support(qm)` so older or DAE-less hardware exits early without side effects.
- Initialization path: `hisi_dae_set_user_domain()` kicks DAE memory init and waits for the done bit; `hisi_dae_set_alg()` appends names only when UACCE is active.
- Error path: enable functions clear pending sources, program CE/NFE/FE masks, enable master-OOO shutdown behavior, and finally unmask interrupts.
- Recovery path: `hisi_dae_get_err_result()` reads the DAE status register, logs decoded errors, requests reset when NFE bits are present, otherwise clears and reenables reporting.
- Recovery support also includes explicit close/open of AXI master OOO state for reset sequencing.

## Dependencies
- Depends on `struct hisi_qm`, version fields, caps bits, and the shared accelerator error contract from the HiSilicon QM stack.
- Depends on UACCE state in `qm->uacce` when advertising DAE algorithms.
- Consumed by `zip_main.c`, which calls these helpers during hardware init, algorithm advertisement, and error handling.

## Integration Points
- Integrates with ZIP core bring-up through `hisi_zip_set_user_domain_and_cache()` and `hisi_zip_qm_init()`.
- Integrates with the shared QM recovery path via `hisi_zip_err_ini`, where DAE status contributes to reset decisions.
- Integrates with user-space acceleration by extending `qm->uacce->algs`.

## Risks
- The DAE algorithm string handling assumes sufficient remaining space in `qm->uacce->algs`; overflow is checked, but any change to the maximum buffer size or default strings must preserve that check.
- Error result handling treats any NFE bit as reset-worthy. If future hardware reclassifies bits, the driver could become too aggressive or too permissive during recovery.
- DAE support is version- and capability-dependent, so misreported caps would lead either to skipped initialization or invalid register access.

## Test/Build Signals
- Build signals come from successful linkage into `hisi_zip.o` and use by `zip_main.c`.
- Runtime success signals include successful DAE memory init polling, algorithm names appearing in the UACCE algorithm list, and silent no-op behavior on hardware without the DAE capability bit.
- Failure signals include DAE memory init timeout, algorithm-name-too-long logs, and reset requests returned from `hisi_dae_get_err_result()`.

