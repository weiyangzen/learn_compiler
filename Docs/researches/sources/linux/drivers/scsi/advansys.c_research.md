# Research: sources/linux/drivers/scsi/advansys.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_4778ac3d185b_0001: lines 1-8606
- chunk_2d46cca31d4e_0002: lines 8607-11554

## Synthesized Findings

### chunk_4778ac3d185b_0001 lines 1-8606

# Chunk Research: chunk_4778ac3d185b_0001

Source path: `sources/linux/drivers/scsi/advansys.c`
Line range: 1-8606

## Scope

This chunk covers the beginning and most of the operational core of the Linux AdvanSys SCSI host adapter driver. It includes the file headers, kernel/SCSI includes, constants, narrow-board and wide-board hardware structure definitions, debug/proc reporting helpers, firmware loading, chip initialization for narrow ASC1000 and wide ASC3550/38C0800/38C1600 families, interrupt handling, reset handling, per-device configuration, request construction, and queue submission.

The range ends in the middle of `AscInitAscDvcVar()` immediately after `asc_dvc->bug_fix_cntl = 0;`, so the narrow-board device-variable initialization path is incomplete in this chunk.

## APIs And Data Defined

- Driver identity and feature macros: `DRV_NAME`, `ASC_VERSION`, `ADVANSYS_STATS`, PCI vendor/device IDs, bus-type flags, queue/status/control bit masks, SCSI negotiation constants, EEPROM fields, firmware microcode memory offsets, register offsets, and narrow/wide chip capability flags.
- Low-level I/O API macros for narrow adapters use port I/O wrappers: `inp()`, `outp()`, `inpw()`, `outpw()`, `AscGetChip*()`, `AscSetChip*()`, `AscReadLram*()`, and `AscWriteLram*()`.
- Wide-adapter I/O API macros use MMIO: `ADV_MEM_READB/W`, `ADV_MEM_WRITEB/W/DW`, `AdvReadByteRegister()`, `AdvWriteWordRegister()`, `AdvReadWordLram()`, `AdvWriteDWordLramNoSwap()`, and related register/LRAM access helpers.
- Narrow request and completion structures are defined: `ASC_SCSIQ_1` through `ASC_SCSIQ_4`, `ASC_QDONE_INFO`, `ASC_SG_LIST`, `ASC_SG_HEAD`, `ASC_SCSI_Q`, BIOS request forms, and RISC queue forms. These structures mirror the ASC1000 microcode queue layout and rely on fixed offsets such as `ASC_SCSIQ_B_STATUS`, `ASC_SCSIQ_D_DATA_ADDR`, and `ASC_SCSIQ_CDB_BEG`.
- Narrow adapter state structures include `ASC_DVC_CFG`, `ASC_DVC_VAR`, `ASC_DVC_INQ_INFO`, `ASC_CAP_INFO`, `ASCEEP_CONFIG`, and the overrun-buffer fields used for DMA.
- Wide EEPROM and adapter structures include `ADVEEP_3550_CONFIG`, `ADVEEP_38C0800_CONFIG`, `ADVEEP_38C1600_CONFIG`, `ADV_CARR_T`, `ADV_DVC_CFG`, `ADV_SG_BLOCK`, `ADV_SCSI_REQ_Q`, `adv_sgblk_t`, `adv_req_t`, and `ADV_DVC_VAR`. Multi-byte fields consumed by firmware are explicitly little-endian.
- Driver-private state is centralized in `struct asc_board`, which combines Linux `Scsi_Host` linkage, board flags, narrow/wide device variables, EEPROM snapshots, statistics, narrow SDTR data, wide MMIO/remap state, request DMA memory, SG DMA pool, and BIOS metadata.
- Linux SCSI entry points visible here include `advansys_info()`, `advansys_sdev_configure()`, `advansys_queuecommand_lck()`, `DEF_SCSI_QCMD(advansys_queuecommand)`, `advansys_reset()`, `advansys_biosparam()`, and `advansys_interrupt()`.
- Debug and reporting helpers print driver, EEPROM, board, BIOS, device, stats, and request structures, gated by `ADVANSYS_DEBUG`, `ADVANSYS_STATS`, and `CONFIG_PROC_FS`.

## Control Flow

Initialization flow visible in this chunk:

1. Narrow ASC1000 setup uses `AscInitAsc1000Driver()`: optionally reset SCSI bus, validate chip signature, disable interrupts, initialize LRAM queue links, load `advansys/mcode.bin` via `request_firmware()`, verify checksum, write microcode metadata, map the overrun buffer for DMA, set the RISC PC, start the chip, and enable interrupts.
2. Wide setup uses chip-family-specific initializers: `AdvInitAsc3550Driver()`, `AdvInitAsc38C0800Driver()`, and `AdvInitAsc38C1600Driver()`. Each validates `chip_type`, saves BIOS/RISC variables, loads a family firmware blob, verifies/decompresses it through `AdvLoadMicrocode()`, restores BIOS memory, writes microcode defaults, programs SCSI configuration/termination, initializes carrier queues, starts RISC execution, and optionally resets the SCSI bus.
3. The ASC38C1600 path adds local RAM BIST pre-test and RAM test before firmware loading, enables PPR/AIPP where applicable, uses the COMMA register for carrier notification, and applies the documented 16 KiB memory workaround.

I/O submission flow:

1. `advansys_queuecommand_lck()` records stats and calls `asc_execute_scsi_cmnd()`.
2. `asc_execute_scsi_cmnd()` chooses narrow or wide behavior through `ASC_NARROW_BOARD(boardp)`.
3. Narrow commands are built by `asc_build_req()`, which maps the sense buffer, maps the data SG list, allocates a flexible `ASC_SG_HEAD` when needed, fills CDB/target/tag fields, and returns `ASC_NOERROR`, `ASC_BUSY`, or `ASC_ERROR`.
4. Narrow commands are submitted by `AscExeScsiQueue()`, which computes required microcode queue slots, handles SDTR message-out setup, applies old-chip bug workarounds, checks per-target and total queue limits, writes SG and command queues into LRAM, advances the free queue head, and updates queue counters.
5. Wide commands are built by `adv_build_req()`, which indexes the preallocated `adv_req_t` array by block tag, stores `scp` in `host_scribble`, maps sense/data DMA, creates chained `ADV_SG_BLOCK`s from `adv_sgblk_pool`, and fills `ADV_SCSI_REQ_Q`.
6. Wide commands are submitted by `AdvExeScsiQueue()`, which allocates a carrier, links the request onto the initiator command queue, updates pending-carrier count, and notifies firmware by tickle register or COMMA register depending on chip type.

Completion and interrupt flow:

1. `advansys_interrupt()` locks `shost->host_lock`, dispatches to `AscISR()` or `AdvISR()`, updates interrupt stats, and returns `IRQ_HANDLED` only when a relevant interrupt is observed.
2. `AscISR()` rejects uninitialized/reentrant states, acknowledges narrow interrupts, handles chip-halted negotiation events through `AscIsrChipHalted()`, drains done queues through `AscIsrQDone()`, restores LRAM/control state, and clears `is_in_int`.
3. `AscIsrQDone()` copies completion data out of LRAM, frees SG queue entries, updates per-device and global queue counters, handles queue-full throttling recovery, normalizes selected error cases, and calls `asc_isr_callback()` unless callback suppression is requested.
4. `asc_isr_callback()` resolves the SCSI command by tag, unmaps the narrow sense DMA buffer, translates firmware status into Linux SCSI result bytes, records residual underruns, marks initialized target IDs, and completes via `asc_scsi_done()`.
5. `AdvISR()` reads and clears wide interrupt status, dispatches asynchronous event callbacks for INTRB conditions, walks completed response carriers, recycles carriers to the freelist, normalizes good-status completions, and calls `adv_isr_callback()`.
6. `adv_isr_callback()` resolves the command from `srb_tag` and `host_scribble`, clears backreferences, unmaps sense DMA, translates status/result, records residual underruns, completes the command, and frees per-request wide SG blocks.

Reset and device-configuration flow:

- `advansys_reset()` reinitializes narrow firmware with `AscInitAsc1000Driver()` or wide firmware with `AdvResetChipAndSB()`, then polls `AdvISR()` for wide completions after reset.
- `AdvResetChipAndSB()` saves negotiated per-target variables, clears the BIOS signature to force a SCSI reset during reinitialization, resets the chip, reruns the proper wide initializer, restores BIOS signature and negotiation state, and returns boolean-style status.
- `advansys_sdev_configure()` delegates to narrow or wide configuration. Narrow configuration updates SDTR and tagged-queue bits in `ASC_DVC_VAR` and microcode LRAM. Wide configuration enables WDTR/SDTR/PPR/tag queuing in firmware variables based on EEPROM capability masks and `struct scsi_device` capability fields.
- `advansys_biosparam()` reports translated geometry based on narrow `ASC_CNTL_BIOS_GT_1GB` or wide `BIOS_CTRL_EXTENDED_XLAT`.

## State And Data Effects

- Hardware state is changed through port I/O and MMIO: chip control/status, SCSI configuration, RISC control, DMA configuration, interrupt enables, LRAM address/data windows, EEPROM command/data registers, tickle registers, and COMMA carrier notification.
- Firmware state is stored in adapter LRAM. The chunk writes microcode images, code checksums, microcode version/date fields, queue head/tail variables, negotiation bitmasks, per-target queue depths, default SCSI config, default memory config, BIOS memory regions, and idle command parameters.
- DMA state includes narrow overrun buffer mapping, per-command sense buffer mappings, SCSI data SG mappings through `scsi_dma_map()`, wide `adv_req_t` request DMA addresses, wide carrier DMA addresses, and SG block DMA-pool allocations.
- Queue state is split by adapter family. Narrow boards track LRAM queue numbers, `cur_total_qng`, `cur_dvc_qng[]`, `max_dvc_qng[]`, `last_q_shortage`, `queue_full_or_busy`, `unit_not_ready`, and `reqcnt[]`. Wide boards track carrier freelist, `icq_sp`, `irq_sp`, `carr_pending_cnt`, preallocated request slots, and linked SG blocks.
- Negotiation state includes narrow `init_sdtr`, `sdtr_done`, `sdtr_data[]`, `pci_fix_asyn_xfer`, and wide `wdtr_able`, `sdtr_able`, `ppr_able`, `tagqng_able`, plus firmware LRAM mirrors such as `ASC_MC_SDTR_DONE`, `ASC_MC_WDTR_DONE`, and `ASC_MC_PPR_ABLE`.
- Linux-visible command state is updated through `scp->result`, status/host byte setters, residual counts, `host_scribble`, `scsi_change_queue_depth()`, `scsi_dma_unmap()`, and `scsi_done()`.
- Statistics state is updated with `ASC_STATS()` and `ASC_STATS_ADD()` when `ADVANSYS_STATS` is enabled.

## Dependencies

- Linux kernel infrastructure: module support, firmware loader, PCI/ISA/EISA bus support, I/O port/MMIO accessors, DMA mapping and DMA pools, spinlocks, delays, procfs/seq_file reporting, block layer tags, and SCSI midlayer APIs.
- SCSI definitions and helpers: `struct scsi_cmnd`, `struct scsi_device`, `struct Scsi_Host`, `scsi_cmd_priv()`, `scsi_cmd_to_rq()`, `scsi_host_find_tag()`, `scsi_dma_map()`, `scsi_dma_unmap()`, `scsi_for_each_sg()`, `scsi_change_queue_depth()`, `DEF_SCSI_QCMD`, status-byte helpers, command opcodes, queue tag values, and SCSI status constants.
- Firmware files are runtime dependencies: `advansys/mcode.bin`, `advansys/3550.bin`, `advansys/38C0800.bin`, and `advansys/38C1600.bin`.
- Hardware/firmware contracts are implicit dependencies. Fixed struct layouts, queue offsets, LRAM addresses, carrier alignment, and little-endian fields must match the adapter microcode.
- Later code outside this chunk provides EEPROM parsing, final device-variable initialization, board probing/allocation, host template registration, release paths, and bus-specific probe/remove/module entry points.

## Risks And Invariants

- Many structures are firmware ABIs, not ordinary internal C structs. Reordering or resizing `ADV_SCSI_REQ_Q`, `ADV_CARR_T`, narrow queue structures, or SG blocks would break microcode DMA interpretation.
- Endianness handling is critical. Firmware fields are little-endian, while port I/O helpers and comments rely on architecture-specific byte swapping. Missing `cpu_to_le32()`/`le32_to_cpu()` around DMA addresses or counts would corrupt requests.
- DMA cleanup has several early-return paths. In this chunk, some `adv_build_req()` failure branches after sense mapping or SG mapping return busy/error without visibly unmapping the sense buffer; merged analysis should inspect later fixes or historical expectations before changing behavior.
- `AdvBuildCarrierFreelist()` computes `if (i == carr_num)` inside a loop bounded by `i < carr_num`, making the apparent final-entry sentinel branch unreachable. The freelist still starts at carrier 1 and `adv_get_next_carrier()` rejects invalid offsets, but this is a visible invariant/risk for carrier-chain correctness.
- `adv_get_carrier()` and `adv_get_reqp()` use `BUG_ON()` for offset bounds. Bad firmware/carrier data can panic the kernel instead of failing a command gracefully.
- `AdvSendIdleCmd()` calls `BUG()` on timeout. A hung adapter or broken microcode idle command path becomes a kernel panic path.
- `AscIsrQDone()` contains a comment that `false_overrun` is always false; the overrun normalization branch is effectively disabled.
- Narrow request SG handling allocates `ASC_SG_HEAD` with `GFP_ATOMIC` and frees it immediately after `AscExeScsiQueue()` because the actual SG entries are copied into adapter LRAM. This is only safe while firmware does not retain the host pointer.
- Wide request handling stores `adv_req_t *` in `scp->host_scribble`; completion must clear it before freeing SG blocks to avoid duplicate completion or stale-pointer reuse.
- The driver depends on block-layer tags being bounded by the preallocated wide request array and on narrow tags being offset by one because firmware reserves tag zero.
- Queue-depth and queue-full recovery logic mutates per-target max depths at interrupt time. Incorrect accounting can permanently throttle or overrun device queues.
- Several reset paths sleep or delay for long periods (`mdelay(scsi_reset_wait * 1000)`) and must remain in contexts where sleeping/delay semantics are acceptable.
- The chunk is cut inside `AscInitAscDvcVar()`. Any conclusion about completed narrow variable defaults, EEPROM-derived setup, or chip-version handling requires the next chunk.

## Unresolved Cross-Chunk References

- `AscInitAscDvcVar()` continues after line 8606. The remaining assignments, chip version handling, queue-depth initialization, DMA count setup, SDTR period table selection, and bug-fix flag setup are outside this chunk.
- EEPROM read/write and configuration import functions start after this chunk, including `AscWriteEEPCmdReg()`, `AscReadEEPWord()`, `AscGetEEPConfig()`, `AscInitFromEEP()`, `AscInitGetConfig()`, `AscInitSetConfig()`, and wide EEPROM import functions.
- Wide board allocation and host registration are outside this range: `AdvInitGetConfig()`, `advansys_wide_init_chip()`, `advansys_wide_free_mem()`, `advansys_board_found()`, bus probe/remove functions, module init/exit, and any `scsi_host_template` wiring.
- The source range does not include the final release path that should unmap the narrow overrun buffer and free wide DMA resources, so lifecycle balance can only be partially checked here.
- The requested chunk includes calls to helper functions whose definitions are later in the file; examples include EEPROM helpers, board probe/setup helpers, and final module-registration code.
- The file's complete behavior depends on the following chunk for probe-time decisions that set `boardp->flags`, `ASC_DVC_VAR.bus_type`, firmware config fields, DMA memory allocation, IRQ registration, and SCSI host parameters.


### chunk_2d46cca31d4e_0002 lines 8607-11554

# Chunk Research: chunk_2d46cca31d4e_0002

Source: `sources/linux/drivers/scsi/advansys.c`
Line range: 8607-11554

## Scope

This chunk covers the tail of narrow-board device-variable initialization, narrow EEPROM read/write and configuration application, wide-board EEPROM defaults/read/write/application for PCI boards, the common `scsi_host_template`, board bring-up and release, VLB/EISA/PCI probe/remove paths, and module registration.

## APIs and Entry Points

- `AscInitAscDvcVar()` tail, lines 8607-8663: finishes initializing `ASC_DVC_VAR` defaults for narrow boards, including queue counters, tagged-queue flags, default SCSI ID, DMA count, transfer-period table, Ultra PCI detection, and per-target queue/tag defaults.
- Narrow EEPROM helpers, lines 8665-8926:
  - `AscWriteEEPCmdReg()` retries writes to the EEPROM command register and verifies the readback.
  - `AscWaitEEPRead()` and `AscWaitEEPWrite()` provide fixed `mdelay()` waits.
  - `AscReadEEPWord()` disables EEPROM writes, sends a read command, and returns `IOP_EEP_DATA`.
  - `AscGetEEPConfig()` reads `ASCEEP_CONFIG` words, handles VL versus non-VL address ranges, byte-unswaps char fields with `le16_to_cpu()`, and returns the checksum sum.
  - `AscTestExternalLram()` probes queue-address LRAM for external memory by writing `0x55AA` at queue 241 and restoring on success.
  - `AscWriteEEPDataReg()`, `AscWriteEEPWord()`, `AscSetEEPConfigOnce()`, and `AscSetEEPConfig()` write and verify EEPROM contents, with checksum regeneration and retry loops.
- Narrow configuration entry points, lines 8928-9230:
  - `AscInitFromEEP()` stops/resets the chip if needed, reads EEPROM, recovers selected auto-config fields, handles checksum failure and EEPROM-less Ultra 3050 defaults, maps EEPROM values into `ASC_DVC_VAR`/`ASC_DVC_CFG`, clamps queue depths, sets target transfer defaults, and may rewrite EEPROM.
  - `AscInitGetConfig()` verifies the signature, calls `AscInitAscDvcVar()` and `AscInitFromEEP()`, caps reset wait, and logs warnings/errors.
  - `AscInitSetConfig()` verifies the signature again, repairs config MSW bits, resolves command-queuing/disconnect conflicts, applies PCI bug-fix flags for older narrow PCI devices, and sets the chip SCSI ID for non-PCI paths.
- Wide EEPROM static data and helpers under `CONFIG_PCI`, lines 9248-10604:
  - `Default_3550_EEPROM_Config`, `Default_38C0800_EEPROM_Config`, and `Default_38C1600_EEPROM_Config` provide fallback EEPROM layouts.
  - `ADVEEP_*_Config_Field_IsChar` tables mark which 16-bit EEPROM words hold byte fields needing endian correction.
  - `AdvWaitEEPCmd()` waits for `ASC_EEP_CMD_DONE` and calls `BUG()` if the command does not complete.
  - `AdvReadEEPWord()` reads one wide EEPROM word.
  - `AdvSet3550EEPConfig()`, `AdvSet38C0800EEPConfig()`, and `AdvSet38C1600EEPConfig()` write config words, checksum word, and OEM/control words, using field tables for byte swapping.
  - `AdvGet3550EEPConfig()`, `AdvGet38C0800EEPConfig()`, and `AdvGet38C1600EEPConfig()` read EEPROMs, return the checksum sum over config words, and endian-correct char fields.
  - `AdvInitFrom3550EEP()`, `AdvInitFrom38C0800EEP()`, and `AdvInitFrom38C1600EEP()` validate EEPROM checksums, restore defaults and serial numbers on failure, rewrite EEPROM, map EEPROM settings into `ADV_DVC_VAR`/`ADV_DVC_CFG`, clamp queue depths, derive SDTR masks for 38C0800/38C1600, and map termination policy.
  - `AdvInitGetConfig()` prepares wide PCI configuration, records PCI parity handling, validates chip type/signature, resets the chip, dispatches to the chip-specific EEPROM initializer, and logs warnings/errors.
- Common SCSI template and board lifecycle, lines 10606-11182:
  - `advansys_template` wires the driver into the SCSI midlayer with info, queuecommand, reset, BIOS param, device configure, optional proc show, and per-command private storage.
  - `advansys_wide_init_chip()` allocates coherent carrier/request memory and an SG DMA pool, then calls the chip-specific wide microcode initializer.
  - `advansys_wide_free_mem()` releases wide-board DMA resources.
  - `advansys_board_found()` is the central bring-up routine for narrow and wide boards. It initializes board-private state, reads board config, saves EEPROM snapshots for proc output, configures `Scsi_Host` limits, reads BIOS metadata, requests IRQs, initializes chip firmware, registers the host, and scans.
  - `advansys_release()` removes the SCSI host, frees IRQs and board resources, and drops the host reference.
- Bus front ends and module registration, lines 11184-11554:
  - VLB: `_asc_def_iop_base`, `advansys_vlb_irq_no()`, `advansys_vlb_probe()`, `advansys_vlb_remove()`, and `advansys_vlb_driver`.
  - EISA: `advansys_eisa_table`, `struct eisa_scsi_data`, `advansys_eisa_irq_no()`, `advansys_eisa_probe()`, `advansys_eisa_remove()`, and `advansys_eisa_driver`.
  - PCI: `advansys_pci_tbl`, `advansys_set_latency()`, `advansys_pci_probe()`, `advansys_pci_remove()`, and `advansys_pci_driver`.
  - Module entry/exit: `advansys_init()` registers VLB, EISA, then PCI drivers with rollback; `advansys_exit()` unregisters in reverse order. Firmware declarations name narrow and wide microcode blobs.

## Control Flow

- Narrow probe path:
  1. Bus probe allocates a `Scsi_Host` and calls `advansys_board_found()` with `ASC_IS_VL`, `ASC_IS_EISA`, or `ASC_IS_PCI`.
  2. `advansys_board_found()` initializes `ASC_DVC_VAR`, chooses IRQ sharing policy, and calls `AscInitGetConfig()`.
  3. `AscInitGetConfig()` calls `AscInitAscDvcVar()` and `AscInitFromEEP()`.
  4. `AscInitFromEEP()` stops/resets hardware, reads EEPROM, normalizes config, sets queue/SDTR/tag/scsi-id state, and optionally rewrites a bad EEPROM.
  5. `advansys_board_found()` snapshots EEPROM-derived state, calls `AscInitSetConfig()`, configures `Scsi_Host`, requests IRQ, allocates `overrun_buf`, calls `AscInitAsc1000Driver()`, adds the host, and scans.
- Wide PCI probe path:
  1. `advansys_pci_probe()` enables the PCI device, requests regions, sets bus mastering/latency, allocates `Scsi_Host`, marks wide devices via `ASC_IS_WIDE_BOARD`, and calls `advansys_board_found()`.
  2. `advansys_board_found()` maps PCI BAR 1 with `pci_ioremap_bar()`, sets `ADV_DVC_VAR` pointers/chip type, and calls `AdvInitGetConfig()`.
  3. `AdvInitGetConfig()` validates signature/chip type, resets the chip, and dispatches to `AdvInitFrom3550EEP()`, `AdvInitFrom38C0800EEP()`, or `AdvInitFrom38C1600EEP()`.
  4. The selected `AdvInitFrom*EEP()` reads EEPROM, repairs default config on checksum failure, maps settings into runtime state, and returns warning bits.
  5. `advansys_board_found()` snapshots wide EEPROM-derived state, configures `Scsi_Host`, reads BIOS LRAM metadata, requests IRQ, calls `advansys_wide_init_chip()`, adds the host, and scans.
- Error paths in `advansys_board_found()` unwind in stages: wide `iounmap()` on config failure, IRQ free after `request_irq()`, narrow overrun or wide DMA memory cleanup after chip-init failure, then host/region cleanup in the bus-specific probe caller.

## State and Data Mutations

- Narrow runtime state:
  - `ASC_DVC_VAR` receives bus type, driver pointer, config pointer, I/O base, queue counters, chip version, SDTR table/indexes, max DMA count, SCSI ID, queue limits, EEPROM flags, `init_state`, `err_code`, and per-target queue/tag/period state.
  - `ASC_DVC_CFG` receives SDTR/disconnect/tag settings, chip SCSI ID, adapter info, max tag queue per target, and later proc snapshot data through `boardp->eep_config.asc_eep`.
  - `asc_dvc->bus_type` may be rewritten from `ASC_IS_PCI` to `ASC_IS_PCI_ULTRA`; later code explicitly warns to use bitwise tests only.
- Wide runtime state:
  - `ADV_DVC_VAR` receives driver/config pointers, chip type, memory-mapped I/O base, parity-control flag, chip version, EEPROM capability masks (`wdtr_able`, `sdtr_able`, `ppr_able`, `tagqng_able`, `ultra_able`), queue limits, host SCSI ID, start-motor mask, BIOS controls, termination, and DMA carrier state.
  - `ADV_DVC_CFG` receives disconnect enable, serial words, termination, and control flags.
  - `boardp` stores wide BAR mapping, legacy I/O port, request-pool pointers, SG pool, BIOS LRAM fields, EEPROM snapshots, IRQ, device pointer, and `init_tidmask`.
- `Scsi_Host` state:
  - The common path sets channel, target/LUN/CDB limits, `io_port`, `this_id`, `can_queue`, `sg_tablesize`, BIOS base, `dma_channel`, and eventually registers/scans with the SCSI core.
- Hardware state:
  - EEPROM command/data registers, config MSW/LSW, chip reset/control registers, GPIO for 38C1600 function 1, LRAM BIOS fields, PCI command/latency registers, interrupt registration, and chip microcode initialization are all touched.

## Dependencies

- Earlier in the file:
  - Structs and constants: `ASC_DVC_VAR`, `ADV_DVC_VAR`, `ASC_DVC_CFG`, `ADV_DVC_CFG`, `ASCEEP_CONFIG`, `ADVEEP_*_CONFIG`, `struct asc_board`, `ASC_NARROW_BOARD`, board flags, chip IDs, EEPROM address ranges, queue limits, transfer constants, termination masks, and warning/error codes.
  - Register helpers/macros: `AscGetChip*`, `AscSetChip*`, `AdvRead*Register`, `AdvWrite*Register`, `AdvReadWordLram`, `inp/inpw/outp/outpw`, `AscFindSignature()`, `AdvFindSignature()`, `AscGetChipBiosAddress()`, and LRAM/queue address helpers.
  - Firmware/microcode initializers and ISR paths: `AscInitAsc1000Driver()`, `AdvInitAsc3550Driver()`, `AdvInitAsc38C0800Driver()`, `AdvInitAsc38C1600Driver()`, `advansys_interrupt()`, `advansys_queuecommand()`, `advansys_reset()`, `advansys_biosparam()`, `advansys_sdev_configure()`, and optional proc/debug functions.
- Kernel APIs:
  - SCSI: `scsi_host_alloc()`, `shost_priv()`, `scsi_add_host()`, `scsi_scan_host()`, `scsi_remove_host()`, `scsi_host_put()`, `struct scsi_host_template`.
  - PCI/EISA/ISA driver cores: `pci_enable_device()`, `pci_request_regions()`, `pci_ioremap_bar()`, `pci_set_master()`, `pci_{read,write}_config_*()`, `pci_register_driver()`, `eisa_driver_register()`, `isa_register_driver()`, and related remove/unregister helpers.
  - DMA/IRQ/resource management: `dma_alloc_coherent()`, `dma_free_coherent()`, `dma_pool_create()`, `dma_pool_destroy()`, `dma_unmap_single()`, `request_irq()`, `free_irq()`, `request_region()`, `release_region()`, `iounmap()`, `kzalloc()`, `kfree()`.

## Risks and Edge Cases

- `AdvWaitEEPCmd()` calls `BUG()` if a wide EEPROM command never completes, which turns an EEPROM/hardware timeout into a fatal kernel failure rather than a recoverable probe error.
- Several EEPROM paths rewrite hardware EEPROM automatically after checksum failure. This repairs defaults but can permanently overwrite partially valid configuration, though serial words are preserved.
- Narrow `AscInitFromEEP()` treats checksum failure on `ASC_CHIP_VER_PCI_ULTRA_3050` as an EEPROM-less board and fills synthetic defaults, including adapter info marker `0xBB`.
- `AscTestExternalLram()` only restores the saved LRAM word if the test write reads back successfully. On a failed test, the attempted write may still have changed hardware state without restoration.
- `advansys_wide_init_chip()` allocates multiple DMA resources; on an allocation failure it returns `ADV_ERROR` without locally freeing already allocated resources. The caller's `err_free_mem` path handles this, so callers must preserve that unwind contract.
- `advansys_eisa_probe()` frees failed `data->host[]` entries with `kfree()` in `free_data`, but successful host allocations are normally owned/released via `advansys_release()` and `scsi_host_put()`. Cross-check with current kernel ownership expectations is needed outside this chunk.
- `advansys_vlb_probe()` sets `board->irq` from `advansys_vlb_irq_no()` but does not reject zero locally; `request_irq()` later reports invalid IRQ. This is functional but makes the failure later and less specific.
- `advansys_board_found()` passes `pdev` into `AscInitSetConfig()` for narrow non-PCI boards as `NULL`; this is safe only because the `pdev->device` access is guarded by `asc_dvc->bus_type & ASC_IS_PCI`.
- `asc_dvc->bus_type` mutation to `ASC_IS_PCI_ULTRA` means exact equality checks against `ASC_IS_PCI` after `AscInitGetConfig()` can be wrong. The chunk includes one comment warning about this dependency.
- Endian handling depends on the `*_Field_IsChar` tables matching the packed EEPROM struct layouts exactly. Any struct layout change must update the corresponding table.

## Unresolved Cross-Chunk References

- The beginning of `AscInitAscDvcVar()` is before this chunk; earlier default initialization may affect fields not visible here.
- Definitions of EEPROM structs and field ordering are before this chunk; correctness of checksum loops and char-field tables depends on those definitions.
- `AscInitAsc1000Driver()` and the wide `AdvInitAsc*Driver()` implementations are earlier; this chunk allocates resources and invokes them but does not show how microcode consumes `carrier`, `adv_reqp`, queue limits, or termination state.
- ISR, queuecommand, reset, BIOS parameter, and per-device configuration callbacks are outside this chunk but are referenced by `advansys_template` and by requested IRQs.
- Proc/debug reporting functions earlier in the file consume the EEPROM snapshots populated by `advansys_board_found()`.
- The top-level build configuration (`CONFIG_PCI`, `CONFIG_ISA`, `CONFIG_PROC_FS`) determines which pieces compile and which bus paths are reachable.

