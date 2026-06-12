# Research: sources/linux/drivers/block/mtip32xx/mtip32xx.h

## Purpose
`mtip32xx.h` is the private contract for the Micron P320 block driver. It defines hardware constants, timeout policy, driver state flags, AHCI/FIS/PRD layout, and the core in-memory objects shared across `mtip32xx.c`.

## Important APIs/data structures
- Device constants and policy macros include PCI IDs, `MTIP_DRV_NAME`, `MTIP_DRV_VERSION`, slot-group limits, SG limits, and timeout values such as `MTIP_NCQ_CMD_TIMEOUT_MS`.
- State-bit enums define `MTIP_PF_*` port flags and `MTIP_DDF_*` device flags, plus aggregate masks like `MTIP_PF_PAUSE_IO`, `MTIP_PF_SVC_THD_WORK`, and `MTIP_DDF_STOP_IO`.
- `struct smart_attr` describes packed SMART attribute records used by log-page parsing.
- `struct mtip_work` is the per-slot-group worker payload used by the ISR workqueue.
- `struct host_to_dev_fis` models the ATA host-to-device register FIS written into command tables.
- `struct mtip_cmd_hdr` and `struct mtip_cmd_sg` describe the command-header and PRD formats the controller consumes over DMA.
- `struct mtip_cmd` is the blk-mq PDU, combining command-table memory, scatterlist state, retry counters, direction, and completion status.
- `struct mtip_port` holds MMIO-derived register pointers, DMA allocations for identify/log/sector/FIS storage, outstanding-command tracking, wait queues, and locks.
- `struct driver_data` is the full per-device aggregate, connecting PCI state, `gendisk`, blk-mq tags, `mtip_port`, debugfs, workqueues, and NUMA/IRQ placement.
- `DEFINE_HANDLER(group)` generates the per-slot-group workqueue entry points that dispatch into `mtip_workq_sdbfx()`.

## Control flow
- This header does not execute logic itself, but it shapes nearly all runtime control flow in `mtip32xx.c`.
- PCI probing uses `struct driver_data` as the lifetime owner for the device.
- blk-mq request setup and completion use `struct mtip_cmd`.
- Low-level port initialization, timeout handling, service-thread wakeups, and error recovery all pivot around `struct mtip_port` plus the `MTIP_PF_*`/`MTIP_DDF_*` bit definitions.
- SMART/identify/internal-command paths depend on `struct smart_attr`, `struct host_to_dev_fis`, and the command-header/PRD layout matching hardware expectations exactly.

## Dependencies
- Pulls in kernel synchronization and storage headers: `spinlock.h`, `rwsem.h`, `ata.h`, and `interrupt.h`.
- Assumes blk-mq, PCI, DMA, AHCI/ATA, workqueue, and waitqueue types are available from the translation unit including it.
- Hardware-facing layouts depend on Linux endianness types like `__le32` and packed structure semantics.

## Integration points
- `mtip32xx.c` is the direct consumer of all macros and structures here.
- The block layer consumes `struct driver_data`, `struct mtip_cmd`, and related fields indirectly through blk-mq callbacks.
- ATA/AHCI command formatting paths use `host_to_dev_fis`, `mtip_cmd_hdr`, and `mtip_cmd_sg` as the wire-format bridge to hardware.
- Debug and worker integration depends on the generated handler macro and the embedded `struct work_struct`.

## Risks
- This header encodes hardware ABI. Any field misalignment, endianness mistake, or bit definition drift can silently break the controller protocol.
- Flag fields are heavily overloaded across multiple contexts. Incorrect interpretation of aggregate masks can block IO, suppress recovery, or mis-handle shutdown.
- The command and scatter-gather limits are static (`MTIP_MAX_SG`, `MTIP_MAX_COMMAND_SLOTS`); callers must honor them precisely to avoid overruns or incomplete command programming.
- The dual-use union in `struct mtip_cmd` (`scatterlist[]` vs `icmd`) requires careful contextual ownership in the C file.

## Test/build signals
- Build signal is indirect: successful compilation of `mtip32xx.c` and correct structure layout for DMA programming.
- Runtime validation signals include correct SMART/identify parsing, successful blk-mq operation, and absence of timeout/recovery storms caused by bad header definitions.
- The presence of version/name macros and PCI IDs indicates this header participates in module identity and supported-device matching, but it does not expose standalone tests.
