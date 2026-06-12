# Research: sources/linux/drivers/dma/ste_dma40.c

## Purpose
This is the full DMAEngine driver for the ST-Ericsson DMA40 controller family. It detects controller revision, allocates physical and logical DMA resources, builds descriptor queues, services interrupts, exposes memcpy/slave/cyclic DMAEngine operations, and manages runtime/system power transitions.

## Important APIs/Data Structures
- Core state lives in `struct d40_base`, which owns register mappings, channel arrays, interrupt lookup tables, LCPA/LCLA resources, PM backup storage, and three DMAEngine devices (`dma_slave`, `dma_memcpy`, `dma_both`).
- Per-transfer state is stored in `struct d40_desc`, which contains physical or logical LLI views, a backing pool, progress counters, the async DMA descriptor, and queue linkage.
- Per-channel runtime state is `struct d40_chan`, carrying queues (`prepare_queue`, `pending_queue`, `queue`, `active`, `done`, `client`), the bound physical resource, default register words, and DMAEngine bookkeeping.
- Key public DMAEngine entry points include `d40_alloc_chan_resources()`, `d40_free_chan_resources()`, `d40_prep_memcpy()`, `d40_prep_slave_sg()`, `dma40_prep_dma_cyclic()`, `d40_issue_pending()`, `d40_tx_status()`, `d40_pause()`, `d40_resume()`, and `d40_terminate_all()`.
- Hardware/IRQ support structures include `struct d40_interrupt_lookup`, `struct d40_phy_res`, `struct d40_gen_dmac`, and multiple register initialization/backup tables keyed by controller revision.

## Control Flow
1. Probe path:
   `d40_probe()` optionally builds platform data from DT, detects the PrimeCell revision and channel counts in `d40_hw_detect_init()`, initializes physical-resource maps with `d40_phy_res_init()`, sets up SRAM-backed LCPA/LCLA memory, programs default registers in `d40_hw_init()`, requests the IRQ, initializes DMAEngine devices with `d40_dmaengine_init()`, and registers the OF DMA translator.
2. Channel allocation/config:
   `stedma40_filter()` stores either an explicit slave configuration or a default memcpy configuration. `d40_alloc_chan_resources()` allocates a logical or physical channel via `d40_allocate_channel()`, sets priority/realtime bits, computes default register values, and writes mode configuration if this is the first user of a physical resource.
3. Descriptor preparation:
   `d40_prep_desc()` sizes the transfer, allocates descriptor memory, and initializes the async descriptor. `d40_prep_sg_log()` and `d40_prep_sg_phy()` call into `ste_dma40_ll.c` to encode SG lists. Prepared descriptors are staged on `prepare_queue`, then moved by `d40_tx_submit()` to `pending_queue`.
4. Start/issue path:
   `d40_issue_pending()` splices pending descriptors into the run queue and starts the first one via `d40_queue_start()`, which loads registers/LCPA state with `d40_desc_load()` and kicks the channel with `d40_start()`.
5. Completion path:
   `d40_handle_interrupt()` maps logical or physical interrupt bits to `struct d40_chan`, acknowledges the interrupt, and calls `dma_tc_handle()` for transfer completion. That function advances partial linked lists, reloads cyclic jobs, starts the next queued descriptor, moves finished jobs to `done`, and schedules `dma_tasklet()`. The tasklet completes cookies, invokes callbacks, and frees or returns descriptors to the client-owned cache list.
6. Stop/pause/resume path:
   `d40_channel_execute_command()` routes commands to physical or logical command helpers, which manipulate controller active/event-line state. `d40_pause()`, `d40_resume()`, and `d40_terminate_all()` wrap those commands with locking and runtime PM references.
7. PM path:
   Runtime PM saves and restores global/channel registers in `d40_save_restore_registers()`. System sleep uses `pm_runtime_force_suspend()`/`resume()` and may disable or re-enable the LCPA regulator.

## Dependencies
- Depends on DMAEngine core, OF DMA translation, AMBA PrimeCell ID helpers, clocks, runtime PM, regulators, scatterlists, and the low-level descriptor helpers in `ste_dma40_ll.c`.
- Includes both public config definitions from `ste_dma40.h` and hardware encodings from `ste_dma40_ll.h`.
- Uses DT properties such as `dma-channels`, `memcpy-channels`, `disabled-channels`, and `sram`.

## Integration Points
- Registers three DMAEngine devices so clients can request slave-only, memcpy-only, or mixed-capability channels.
- Exposes an OF DMA translation hook through `d40_xlate()` that converts phandle arguments into `struct stedma40_chan_cfg`.
- Shares descriptor-building logic with `ste_dma40_ll.c`.
- Integrates with runtime PM and system sleep to save controller state across power loss.

## Risks
- The driver carries substantial silicon-revision branching (`v4a` vs `v4b`, revision-specific backup and interrupt tables). A wrong revision interpretation would break interrupt routing or PM restore.
- Logical channels multiplex onto physical resources; allocation, event-line programming, and stop/resume logic all depend on careful shared-state locking.
- Cyclic and partially loaded logical transfers rely on LCLA availability. When LCLA allocation is exhausted the code falls back to partially loaded flows, which are more complex and timing-sensitive.
- Several error paths log and continue; for example interrupt errors print diagnostics but do not appear to perform aggressive recovery.
- Runtime PM calls such as `pm_runtime_get_sync()` are used in many hot paths; mismatched gets/puts would strand power references.

## Test/Build Signals
- Probe emits strong runtime signals: detected revision, physical/logical channel counts, LCPA SRAM mapping, and DMAEngine registration success/failure.
- Transfer health signals include interrupt-driven completion, residue reporting (`stedma40_residue()`), pause/resume behavior, and cyclic callback delivery.
- PM correctness is exercised by runtime suspend/resume register backup and system sleep refusal when channels are active.
