# Research: sources/linux/drivers/scsi/bfa/bfa_core.c

## Purpose

`bfa_core.c` implements the core BFA adapter lifecycle for Fibre Channel IOCFC operation. It owns the IOCFC state machine, response/request queue interrupt processing, IOCFC firmware configuration exchange, DMA memory claiming, submodule attach/start/disable orchestration, completion callback dispatch, default configuration, and several adapter-level IOCFC services such as interrupt coalescing, boot WWN lookup, PBC vport lookup, and Fabric Assigned Address query handling.

## Important APIs/Data Structures

- `bfa_isrs[BFI_MC_MAX]` maps BFI message classes to module ISR functions such as `bfa_fcdiag_intr`, `bfa_fcport_isr`, `bfa_uf_isr`, `bfa_fcxp_isr`, `bfa_lps_isr`, `bfa_rport_isr`, `bfa_itn_isr`, `bfa_ioim_isr`, `bfa_ioim_good_comp_isr`, and `bfa_tskim_isr`.
- `bfa_mbox_isrs[BFI_MC_MAX]` maps mailbox classes, notably IOCFC mailbox replies to `bfa_iocfc_isr`.
- `__bfa_trc` implements circular tracing into `struct bfa_trc_mod_s`.
- `struct bfa_iocfc_s`, defined in `bfa.h`, is the state machine and DMA/queue backing store manipulated by this file.
- IOCFC state functions include `bfa_iocfc_sm_stopped`, `initing`, `dconf_read`, `init_cfg_wait`, `init_cfg_done`, `operational`, `dconf_write`, `stopping`, `enabling`, `cfg_wait`, `disabling`, `disabled`, `failed`, and `init_failed`.
- Public lifecycle/config APIs include `bfa_iocfc_meminfo`, `bfa_iocfc_attach`, `bfa_iocfc_init`, `bfa_iocfc_start`, `bfa_iocfc_stop`, `bfa_cfg_get_meminfo`, `bfa_attach`, `bfa_detach`, `bfa_cfg_get_default`, `bfa_iocfc_enable`, and `bfa_iocfc_disable`.
- Interrupt APIs include `bfa_msix_all`, `bfa_intx`, `bfa_isr_enable`, `bfa_isr_disable`, `bfa_msix_reqq`, `bfa_msix_rspq`, and `bfa_msix_lpu_err`.

## Control Flow

Initialization starts when `bfa_attach` resets memory cursors, attaches IOCFC and FC submodules, and attaches common modules. `bfa_iocfc_attach` installs IOC callbacks, initializes PCI and mailbox handling, selects chip-specific `hwif` functions, claims DMA/KVA memory, initializes wait and completion queues, and places IOCFC in the stopped state.

The IOCFC FSM then drives hardware lifecycle:

1. `IOCFC_E_INIT` or `IOCFC_E_ENABLE` from stopped enters `initing`, which calls `bfa_ioc_enable`.
2. IOC enable completion sends `IOCFC_E_IOC_ENABLED`, moving to dynamic config read and then config wait.
3. `bfa_iocfc_send_cfg` resets queues, fills `struct bfi_iocfc_cfg_s` with queue DMA addresses, shadow pointers, counts, MSI-X mode, throttled IO request count, and config response address, then sends `BFI_IOCFC_H2I_CFG_REQ` through the IOC mailbox.
4. `bfa_iocfc_isr` handles `BFI_IOCFC_I2H_CFG_REPLY`; `bfa_iocfc_cfgrsp` byte-swaps firmware resource counts, configures queue registers, reconfigures submodule resources, installs MSI-X queue handlers, and sends `IOCFC_E_CFG_DONE` when PBC address information is ready.
5. Init completion queues `bfa_iocfc_init_cb`; `bfa_iocfc_start` moves to operational, starts FC port and submodules, and enables queue processing.
6. Stop/disable paths disable IOC, stop interrupt processing, call module IOC-disable hooks, and queue completion callbacks.

The interrupt path consumes hardware rings. `bfa_intx` reads and clears shared interrupt status, drains all response queues when queue processing is enabled, services request queue completions, and handles LPU/error interrupts. `bfa_msix_all` performs a similar path for a shared MSI-X vector; `bfa_msix_reqq` and `bfa_msix_rspq` target specific queues. `bfa_isr_rspq` dispatches each BFI message by message class and acknowledges the response queue consumer index.

## Dependencies

The file includes `bfad_drv.h`, `bfa_modules.h`, and `bfi_reg.h`. It depends on firmware BFI message formats, IOC mailbox services, chip ID helpers, MMIO register definitions, Linux completion primitives, list handling, DMA memory helpers, endian conversion, and the attach/disable/meminfo functions of many BFA submodules.

## Integration Points

`bfa_core.c` is the integration hub for:

- The low-level IOC layer through `bfa_ioc_attach`, `bfa_ioc_enable`, `bfa_ioc_disable`, `bfa_ioc_mbox_send`, `bfa_ioc_mbox_register`, `bfa_ioc_error_isr`, and IOC callbacks.
- Firmware through `BFI_IOCFC_*` mailbox messages and queue register offsets in config responses.
- Hardware-specific register behavior through `bfa_hwcb_*`, `bfa_hwct_*`, and `bfa_hwct2_*` hooks.
- FC transport modules through attach, resource reconfiguration, start, and IOC-disable calls.
- The Linux driver shell through `bfad` completion objects and callback functions such as `bfa_cb_init`.

## Risks

- The FSM has many asynchronous event paths. Unexpected event ordering calls `bfa_sm_fault`, so race changes around IOC enable/disable, config reply, and dynamic config completion are risky.
- Queue processing is guarded by `bfa->queue_process`; enabling it too early or disabling it too late can dispatch stale or invalid messages.
- `bfa_iocfc_cfgrsp` mutates firmware config fields in place from big-endian to CPU order; repeated conversion would corrupt values.
- Firmware config completion only sends `IOCFC_E_CFG_DONE` immediately when `pbc_pwwn != 0`; otherwise completion depends on a later FAA address message.
- Interrupt status handling differs between CT2 and older chips, and error bits require extra register clearing for shared interrupts.
- Request queue wait-resume callbacks run from queue service paths and assume each resumed module can immediately submit without filling the queue again.

## Test/Build Signals

Build signals include successful compilation of all submodule attach prototypes, chip-specific hardware hooks, BFI structures, and mailbox/interrupt register definitions. Runtime signals include IOC init callback completion with `BFA_STATUS_OK`, config reply reception, queue register setup, successful transition to operational, no unhandled ISR warnings, clean enable/disable completions, and correct interrupt behavior in both INTx and MSI-X modes. Failure-path coverage should exercise IOC enable failure, heartbeat failure, stop during init/config, full request queues, and FAA query busy/non-operational cases.

