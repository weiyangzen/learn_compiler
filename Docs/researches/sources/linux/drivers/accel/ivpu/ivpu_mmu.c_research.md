# Research: sources/linux/drivers/accel/ivpu/ivpu_mmu.c

## Purpose
`ivpu_mmu.c` manages the IVPU SMMU block at the device level. It allocates the context-descriptor table, stream table, command queue, and event queue; programs MMU registers; invalidates TLBs; and handles MMU fault/event interrupts.

## Important APIs/data structures
- `struct ivpu_mmu_info`, `struct ivpu_mmu_cdtab`, `struct ivpu_mmu_strtab`, and `struct ivpu_mmu_queue` from `ivpu_mmu.h`.
- Public control APIs: `ivpu_mmu_init()`, `ivpu_mmu_enable()`, `ivpu_mmu_disable()`, `ivpu_mmu_cd_set()`, `ivpu_mmu_cd_clear()`, `ivpu_mmu_invalidate_tlb()`.
- IRQ and diagnostics APIs: `ivpu_mmu_irq_evtq_handler()`, `ivpu_mmu_irq_gerr_handler()`, `ivpu_mmu_evtq_dump()`, `ivpu_mmu_discard_events()`, `ivpu_mmu_disable_ssid_events()`.
- Internal helpers build MMU command queue entries such as `CFGI_ALL`, `TLBI_NH_ASID`, `TLBI_NSNH_ALL`, and `SYNC`.

## Control flow
- Initialization validates hardware ID registers, initializes the MMU mutex, allocates coherent backing memory for tables/queues, links stream-table entries to the context-descriptor table, and enables the MMU.
- `ivpu_mmu_enable()` marks the MMU on, performs a full reset/programming sequence, pushes global config invalidation and TLB invalidation commands, and waits for the command queue consumer.
- Context-descriptor updates go through `ivpu_mmu_cdtab_entry_set()`, which writes the CD entry, flushes it if needed, then issues `CFGI_ALL` and `SYNC` when the MMU is active.
- Event handling drains the MMU event queue. Global/reserved-context faults trigger full recovery; per-context faults mark `file_priv->has_mmu_faults` and queue `context_abort_work`.
- `ivpu_mmu_discard_events()` temporarily disables the event queue to resynchronize producer/consumer pointers after faults, preventing old events from retriggering abort logic.

## Dependencies
- Hardware register access macros from `ivpu_hw_reg_io.h`.
- Device feature helpers and diagnostics from `ivpu_hw.h` and `ivpu_drv.h`.
- Context-level page-table ownership from `ivpu_mmu_context.h`.
- Recovery escalation via `ivpu_pm_trigger_recovery()` in `ivpu_pm.h`.

## Integration points
- `ivpu_mmu_context.c` depends on `ivpu_mmu_cd_set()`, `ivpu_mmu_cd_clear()`, and `ivpu_mmu_invalidate_tlb()` for per-context page-table updates.
- Job and recovery logic depend on MMU fault reporting to mark contexts bad and stop future queue activity.
- Power-management resume paths call `ivpu_mmu_enable()` before firmware boot.

## Risks
- MMU queue sequencing is timing-sensitive. If `SYNC` times out, the file escalates to hardware diagnostics, and any silent ordering bug here can corrupt all contexts.
- Fault handling intentionally mixes lockless checks (`READ_ONCE`) with queued work. Races can cause duplicate abort requests or delayed cleanup if not carefully preserved.
- `ivpu_mmu_cdtab_entry_set()` writes local memory before checking `mmu->on`; callers rely on later invalidation to make those writes live.
- Global/reserved SSIDs are treated specially; accidental reuse would convert normal context faults into full-device recovery.

## Test/build signals
- Build signal: this file is the register-heavy MMU bring-up component and is sensitive to macro/schema drift in HW headers.
- Runtime signals include `MMU`/`IRQ` debug logs, fault prints with SSID/SID/address details, and warning/error output for global error register bits.
- Key validation cases are: boot-time MMU enable, per-context TLB invalidation, event-queue fault handling, event discard after abort, and resume/recovery re-enable paths.
