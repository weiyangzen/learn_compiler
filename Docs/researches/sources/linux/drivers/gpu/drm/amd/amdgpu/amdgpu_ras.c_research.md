# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_ras.c

## Purpose

`amdgpu_ras.c` implements the AMDGPU reliability, availability, and serviceability core. It owns device-level RAS context creation, ASIC capability discovery, feature enable/disable, sysfs/debugfs control surfaces, block registration, error query/injection routing, interrupt dispatch, poison/fatal-error recovery, bad-page retirement, EEPROM-backed bad-page restore/save integration, RMA threshold handling, and RAS event logging.

The file is the central coordinator rather than a per-IP error decoder. Individual IP blocks register `amdgpu_ras_block_object` instances with optional hardware callbacks, while this file provides shared policy, locking, accounting, user interfaces, reset orchestration, and bad-page persistence glue.

## Important APIs And Data Structures

Major externally visible APIs include `amdgpu_ras_init`, `amdgpu_ras_late_init`, `amdgpu_ras_pre_fini`, `amdgpu_ras_fini`, `amdgpu_ras_resume`, `amdgpu_ras_suspend`, `amdgpu_ras_recovery_init`, `amdgpu_ras_init_badpage_info`, `amdgpu_ras_feature_enable`, `amdgpu_ras_feature_enable_on_boot`, `amdgpu_ras_query_error_status`, `amdgpu_ras_query_error_count`, `amdgpu_ras_error_inject`, `amdgpu_ras_reset_error_count`, `amdgpu_ras_reset_error_status`, `amdgpu_ras_interrupt_add_handler`, `amdgpu_ras_interrupt_dispatch`, `amdgpu_ras_interrupt_remove_handler`, `amdgpu_ras_global_ras_isr`, `amdgpu_ras_reset_gpu`, `amdgpu_ras_add_bad_pages`, `amdgpu_ras_save_bad_pages`, `amdgpu_ras_reserve_page`, `amdgpu_ras_register_ras_block`, and RAS event/error-state helpers.

Core strings and identifiers are defined near the top: `ras_error_string`, `ras_block_string`, `ras_mca_block_string`, `get_ras_block_str`, and helper macros for RAS block/error names. `atomic_t amdgpu_ras_in_intr` records whether a global fatal interrupt is active.

The central state is `struct amdgpu_ras` from `amdgpu_ras.h`. This file fills and consumes its feature mask, sysfs/debugfs attributes, block-manager list, `recovery_work`, `eeprom_control`, bad-page threshold, poison mode state, delayed counter work, UMC ECC cache, page retirement thread/fifo/work, RAS event manager, reserved VRAM size, critical-region list, and UniRAS/SMU-driver pointers.

Other important local or shared structures include `struct ras_manager` for per-block state, `struct ras_err_data` and `struct ras_err_node` for query results grouped by socket/die, `struct ras_err_handler_data` for cached bad-page records, `struct ras_ih_data` for software interrupt rings, `struct ras_poison_msg` for deferred poison work, `struct ras_event_manager` for sequence IDs, and `struct eeprom_table_record` for persistent bad-page records.

## Control Flow

Initialization starts in `amdgpu_ras_init`. It allocates one `struct amdgpu_ras` plus per-block manager storage, stores it in `adev->psp.ras_context.ras`, initializes delayed counter work, discovers RAS capability via ASIC/IP version, SR-IOV capability, PSP, VBIOS, poison-mode callbacks, and module masks, then initializes NBIO fatal-error support, the RAS filesystem nodes, ACA/MCA support, event schema, reserved VRAM policy, and critical-region tracking.

`amdgpu_ras_recovery_init` is a second-stage setup that runs after enough device state exists for bad-page handling. It allocates `eh_data`, initializes recovery and page-retirement locks/work/thread/fifo, computes the EEPROM capacity and validates the bad-page threshold, optionally calls `amdgpu_ras_init_badpage_info`, initializes UMC ECC logging, and registers an x86 MCE notifier on supported CPU-connected Aldebaran systems.

Bad-page boot restore flows through `amdgpu_ras_init_badpage_info`. It obtains the RAS SMU driver, initializes `eeprom_control` via `amdgpu_ras_eeprom_init`, reads and converts existing EEPROM records in `amdgpu_ras_load_bad_pages`, reserves restored VRAM pages, checks EEPROM/RMA status, sends bad-page/channel counts to DPM, and may reformat old records to table V3 on newer UMC IP.

Feature/block late init is driven by `amdgpu_ras_late_init`. It initializes or resets ACA/MCA state, skips most guest work unless telemetry is enabled, iterates `adev->ras_list`, and calls each block's custom `ras_late_init` or `amdgpu_ras_block_late_init`. The default block late init enables the feature on boot, optionally harvests persistent EDC counters, adds interrupt handlers, creates sysfs nodes, and caches initial CE/UE counts.

User interfaces are split between debugfs and sysfs. Debugfs `ras_ctrl` parses text or binary `ras_debug_if` payloads for enable, disable, inject, manual page retirement, and address checks. Debugfs `ras_eeprom_reset` resets EEPROM or UniRAS bad-page state. Sysfs exposes block error counts, global feature/version/schema/event state, and bad-page binary data. Query reads call `amdgpu_ras_query_error_status` and usually reset the hardware status afterward on ASICs without read-to-clear semantics.

Error query uses `amdgpu_ras_query_error_status_with_event`. It allocates `ras_err_data`, selects direct, firmware, or virtual query mode via `amdgpu_ras_get_error_query_mode`, acquires a reset-domain read lock, invokes either block hardware ops, MCA/ACA firmware logging, UMC ECC table harvesting, or SR-IOV virtual queries, then updates per-block statistics and emits CPER/report logs.

Error injection uses `amdgpu_ras_error_inject`. UniRAS goes through `amdgpu_ras_mgr_handle_ras_cmd`; SR-IOV guests return success without injecting. Bare-metal paths locate the registered RAS block, convert block/error IDs to PSP TA enums, adjust XGMI-relative addresses when needed, then call a block-specific `ras_error_inject` callback or default to `psp_ras_trigger_error`.

Interrupt handling uses a small software ring per `ras_manager`. `amdgpu_ras_interrupt_dispatch` copies IV entries into the ring and schedules work. The work handler drains entries and routes UMC interrupts to poison creation or legacy UMC callbacks, while non-UMC poison interrupts run poison consumption handling. Fatal global RAS interrupts call `amdgpu_ras_global_ras_isr`, mark a fatal event, set FED state, request mode1 reset, and schedule GPU reset.

Recovery is scheduled by `amdgpu_ras_reset_gpu` and performed by `amdgpu_ras_do_recovery`. It coordinates single-device or XGMI-hive recovery, marks FED state across devices, logs counters for the relevant fatal or poison event, invokes `amdgpu_device_gpu_recover`, handles RMA state, and clears recovery flags. Page retirement is handled by delayed work and a kernel thread that consume poison requests, query UMC, add bad pages, reserve VRAM pages, and save new records to EEPROM.

Teardown reverses setup. `amdgpu_ras_pre_fini` disables enabled features and finalizes recovery state. `amdgpu_ras_fini` releases critical regions, lets each registered block run custom/default fini, removes fs nodes and interrupt handlers, finalizes ACA/MCA, cancels delayed counter work, clears the PSP RAS context, and frees the context.

## Dependencies

This file depends on Linux debugfs, sysfs/device attributes, workqueues, delayed work, kthreads, wait queues, mutexes, atomics, kfifo, radix tree, list sorting, reboot, runtime PM, user-copy helpers, and optional x86 MCE support.

Internal AMDGPU dependencies include `amdgpu.h`, register access helpers, PSP RAS TA commands, VBIOS/ATOM firmware capability queries, XGMI hives, NBIO RAS controllers, reset domains, DPM/SMU messaging, UMC address conversion and page retirement, VRAM manager reservation, MCA/ACA logging, CPER generation, SR-IOV/virtual RAS commands, UniRAS manager commands, and EEPROM persistence through `amdgpu_ras_eeprom.c`.

Compile-time behavior changes under `CONFIG_X86_MCE_AMD`. Runtime behavior depends heavily on ASIC/IP versions, SR-IOV VF state, XGMI CPU connectivity, APU flags, module parameters such as `amdgpu_ras_enable`, `amdgpu_ras_mask`, and `amdgpu_bad_page_threshold`, and optional per-IP callbacks.

## Integration Points

The device lifecycle calls these APIs from AMDGPU bring-up, late init, suspend/resume, pre-fini, and fini paths. Per-IP modules integrate by registering `amdgpu_ras_block_object` entries in `adev->ras_list`; the registered object supplies block identity, callbacks, and hardware ops for query, reset, injection, poison handling, and late fini.

The EEPROM layer integrates through `con->eeprom_control`. `amdgpu_ras_init_badpage_info` initializes and reads persistent records; `amdgpu_ras_save_bad_pages` appends new retired pages; debugfs reset calls `amdgpu_ras_eeprom_reset_table`; recovery can call EEPROM check/recovery.

Reset integration is through `amdgpu_reset_domain_schedule`, `amdgpu_device_gpu_recover`, XGMI hive recovery flags, RAS pre/post reset hooks for UniRAS, FED/RMA state, and emergency restart policy. Memory-management integration is through `amdgpu_vram_mgr_query_page_status`, `amdgpu_vram_mgr_reserve_range`, and critical-region checks to avoid retiring reserved firmware VRAM.

User-visible integration includes `/sys/class/drm/card*/device/ras/` attributes, `/sys/kernel/debug/dri/*/ras/` control files, kernel log event IDs, CPER/RMA records, DPM bad-page and bad-channel notifications, and optional x86 MCE decode-chain notifications.

## Risks

Ordering is a major risk. RAS context must exist before block registration and user nodes, but bad-page EEPROM restore needs UMC/GMC/DPM capabilities that are not all available in the earliest init phase. Moving `amdgpu_ras_recovery_init`, `amdgpu_ras_init_badpage_info`, or late block init can break boot restore, reset, or sysfs creation.

Locking is delicate. EEPROM access uses its own mutex and reset-domain semaphores, while bad-page state uses `recovery_lock`, page reservation uses `page_rsv_lock`, interrupt rings use workqueue ordering, and reset recovery uses atomic flags plus XGMI hive state. Inverting these relationships can deadlock during reset, suspend, or interrupt processing.

Bad-page accounting has multiple units: EEPROM records, physical pages, UMC retire units, MCA-address records, PA records, and SMU-managed record counts. A wrong unit conversion can under-save pages, double-retire pages, or falsely trigger RMA thresholds.

Hardware-version branches are dense. Behavior differs for old UMC versions, UMC 12+, EEPROM V1/V2.1/V3, ACA versus MCA, SR-IOV guests, UniRAS mode, APUs, XGMI CPU-connected GPUs, and specific NBIO/MP0/MP1 versions. Missing a guard can regress a narrow ASIC class.

RAS user controls can be destructive. Manual page retirement warns that it corrupts test EEPROM contents; injection is blocked for existing bad pages and gated by `error_query_ready`, but invalid parsing or address validation mistakes could still affect persistent bad-page state.

## Test And Build Signals

Build signals include successful compilation with and without `CONFIG_X86_MCE_AMD`, debugfs, sysfs, SR-IOV, ACA/MCA, CPER, and relevant AMDGPU IP-version definitions. Signature drift in `amdgpu_ras_block_hw_ops`, UMC callbacks, reset-domain fields, or EEPROM structures should be caught at compile time.

Runtime smoke tests should cover RAS-enabled and RAS-disabled probe, `amdgpu_ras_init`/late-init/fini logs, sysfs group creation/removal, debugfs control node creation, block registration, feature masks, and suspend/resume re-enable paths.

Functional signals include reading per-block error counts, successful query/reset of CE/UE/DE counters, guarded error injection through `ras_ctrl`, bad-page sysfs reads, EEPROM restore/save after simulated page retirement, threshold/RMA behavior, CPER generation, poison creation/consumption interrupt handling, global fatal interrupt reset, and XGMI hive recovery behavior.

