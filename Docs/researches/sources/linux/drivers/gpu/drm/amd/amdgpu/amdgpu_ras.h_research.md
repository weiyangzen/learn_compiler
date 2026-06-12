# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_ras.h

## Purpose

`amdgpu_ras.h` is the public contract for the AMDGPU RAS core. It defines block and error identifiers, RAS event types, persistent bad-page and poison data structures, per-block callback interfaces, the global `struct amdgpu_ras` context, and exported functions used by AMDGPU device lifecycle code and individual IP blocks.

The header also bridges driver-local RAS concepts to firmware-facing interfaces by including `ta_ras_if.h`, exposing conversion helpers from AMDGPU block/error enums to TA enums, and defining SMU EEPROM callback tables used by the EEPROM module.

## Important APIs And Data Structures

The main enums are `enum amdgpu_ras_block`, `enum amdgpu_ras_mca_block`, `enum amdgpu_ras_gfx_subblock`, `enum amdgpu_ras_error_type`, `enum amdgpu_ras_ret`, `enum amdgpu_ras_error_query_mode`, `enum ras_event_type`, and `enum ras_smu_feature_flags`. The block enum covers UMC, SDMA, GFX, MMHUB, ATHUB, PCIE_BIF, HDP, XGMI_WAFL, DF, SMN, SEM, MP0, MP1, FUSE, MCA, VCN, JPEG, IH, MPIO, and MMSCH.

Important macros include boot-status field extractors, `AMDGPU_RAS_FLAG_INIT_BY_VBIOS`, instance-mask helpers, feature socket-ID packing, `AMDGPU_RAS_RESERVED_VRAM_SIZE_DEFAULT`, `AMDGPU_RAS_GET_FEATURES`, event-ID helpers, register-entry helpers, error-status bit masks, and reset-mode flags.

The primary context is `struct amdgpu_ras`. It stores feature/schema state, registered `ras_manager` objects, sysfs/debugfs attributes, recovery work and locks, EEPROM control, bad-page thresholds, poison and page-retirement state, UMC ECC logs, event manager, reserved VRAM size, critical-region tracking, UniRAS enablement, and RAS SMU driver callbacks.

Per-block state and contracts are represented by `struct ras_common_if`, `struct ras_manager`, `struct amdgpu_ras_block_object`, and `struct amdgpu_ras_block_hw_ops`. Hardware ops include callbacks for injection, count/status/address query, count/status reset, poison status, and poison consumption handling.

Error and persistence data structures include `struct ras_err_data`, `struct ras_err_node`, `struct ras_err_info`, `struct ras_err_handler_data`, `struct ras_badpage`, `struct ras_ecc_err`, `struct ras_ecc_log_info`, `struct ras_poison_msg`, and the EEPROM types imported from `amdgpu_ras_eeprom.h`.

The exported function set covers lifecycle, block init/fini, feature control, sysfs/debugfs creation, query/injection/reset, interrupt dispatch, context access, bad-page save/restore, RAS event logging, ACA/MCA debug mode, error-statistic aggregation, boot-status query, page reservation, critical regions, RMA/FED/error-state helpers, poison request queuing, and UniRAS reset hooks.

## Control Flow

The header documents the expected RAS workflow: VBIOS/PSP capabilities establish default features, the RAS framework initializes during IP init, IP blocks add interrupt handlers and sysfs/debugfs nodes, users or internal paths query/inject, and teardown removes fs nodes and interrupt handlers before feature disablement.

Block setup starts when an IP module registers an `amdgpu_ras_block_object` with `amdgpu_ras_register_ras_block`. During late init, the RAS core uses the object's `ras_comm` identity, optional `ras_late_init`/`ras_fini`, interrupt callback, and hardware ops to enable features and expose query/control paths.

Query flow is typed by `struct ras_query_if`, which embeds `ras_common_if` and returns UE/CE/DE counts. Injection flow uses `struct ras_inject_if`, adding address, value, and instance mask. Interrupt flow uses `struct ras_dispatch_if` and `struct ras_ih_if`; the core stores callbacks in `struct ras_ih_data`.

Error result aggregation uses `struct ras_err_data`. IP, MCA, or ACA code can add per-socket/die counts into its `err_node_list`, while the core later updates the owning `ras_manager` and emits logs or reports. Bad-page flow stores persistent records in `struct eeprom_table_record` and tracks in-memory copies through `ras_err_handler_data`.

RAS events use `struct ras_event_manager`, `struct ras_event_state`, and `struct ras_event_id`. Event IDs are acquired and logged for fatal, poison creation, and poison consumption paths, with `RAS_EVENT_INVALID_ID` marking ordinary non-event logs.

## Dependencies

This header depends on Linux debugfs, lists, kfifo, radix tree, AMDGPU Trusted Application RAS interface definitions, EEPROM table definitions, SMUIO topology data, and ACA definitions. It forward-declares `struct amdgpu_iv_entry` and `struct amdgpu_device` through included headers.

The inline TA conversion helpers depend on `TA_RAS_BLOCK__*` and `TA_RAS_ERROR__*` enum values from `ta_ras_if.h`. Several structures refer to AMDGPU BOs, reset and memory concepts, ACA handles, SMU functions, and UMC partition/channel constants defined outside this header.

Compile-time consumers must see this header consistently with `amdgpu_ras.c`, `amdgpu_ras_eeprom.c`, per-IP RAS implementations, PSP/SMU/MCA/ACA code, and device lifecycle code. Structural drift here has broad impact.

## Integration Points

Device-level code uses the lifecycle prototypes and context helpers to allocate, initialize, resume, suspend, finalize, and query RAS state. Per-IP files include this header to register block objects, implement `amdgpu_ras_block_hw_ops`, and use shared query/injection/interrupt structures.

Firmware-facing integration is encoded by `amdgpu_ras_block_to_ta`, `amdgpu_ras_error_to_ta`, `struct ras_eeprom_smu_funcs`, and `struct ras_smu_drv`. EEPROM integration is direct because `struct amdgpu_ras` embeds `struct amdgpu_ras_eeprom_control` and bad-page APIs consume `struct eeprom_table_record`.

User-interface integration is represented by the sysfs/debugfs fields inside `struct amdgpu_ras` and `struct ras_manager`, plus file-operation declarations supplied by `amdgpu_ras_eeprom.h`.

Recovery and reset integration is exposed through `amdgpu_ras_reset_gpu`, `amdgpu_ras_in_recovery`, `amdgpu_ras_pre_reset`, `amdgpu_ras_post_reset`, FED/RMA state helpers, poison request APIs, and critical-region/page-reservation helpers.

## Risks

Enum values are ABI-like within the driver and firmware interactions. Reordering `enum amdgpu_ras_block` or `enum amdgpu_ras_error_type` would affect feature masks, sysfs/debugfs parsing, PSP TA conversion, per-IP block matching, and persisted interpretation.

`struct amdgpu_ras` is large and shared across many subsystems. Adding fields without clear ownership can hide lifecycle or locking requirements. Existing locks separate recovery, page retirement, critical regions, poison injection, EEPROM access, and event state; callers must use the intended APIs rather than manipulating fields directly.

The header mixes legacy RAS, ACA/MCA, UniRAS, SMU-managed EEPROM, SR-IOV, and poison-mode concepts. Callers must respect mode checks in the C implementation; using a structure field without checking mode support can work on one ASIC and fail on another.

Inline TA conversion helpers use `WARN_ONCE` and return default values for unexpected input. That prevents immediate crashes but can route invalid blocks/errors to UMC/NONE defaults, so callers should validate before conversion.

Packed register-field and EEPROM-related structures are sensitive to type size and endianness assumptions. The EEPROM record's in-memory size intentionally differs from wire record size in `amdgpu_ras_eeprom.c`.

## Test And Build Signals

Build coverage should include all per-IP RAS implementations that initialize `amdgpu_ras_block_object` and `amdgpu_ras_block_hw_ops`. Compiler failures around missing callbacks, enum cases, or structure fields are primary signals after header edits.

Runtime validation should confirm that feature masks match `AMDGPU_RAS_BLOCK_MASK`, sysfs/debugfs block names map correctly, PSP TA injection receives the intended block/error enums, and per-block late init creates only supported nodes.

RAS query tests should exercise direct, firmware, virtual, and UniRAS modes. Bad-page tests should verify `struct eeprom_table_record` consumers, page retirement, RMA threshold state, and sysfs bad-page reads. Interrupt tests should verify event IDs, poison/fatal handling, and reset scheduling.

