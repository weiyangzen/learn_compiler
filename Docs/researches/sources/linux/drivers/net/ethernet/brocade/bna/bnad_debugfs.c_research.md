# Research: sources/linux/drivers/net/ethernet/brocade/bna/bnad_debugfs.c

## Purpose
`bnad_debugfs.c` implements per-adapter debugfs files for BNA firmware trace capture, saved firmware trace capture, register read/write access, and driver/IOC/CEE/flash diagnostic information.

## Important APIs/Data Structures
- `struct bnad_debug_info` stores a read buffer, inode-private adapter pointer, and buffer length for debugfs file operations.
- Open/read/release handlers include `bnad_debugfs_open_fwtrc`, `bnad_debugfs_open_fwsave`, `bnad_debugfs_open_reg`, `bnad_debugfs_open_drvinfo`, `bnad_debugfs_read`, `bnad_debugfs_lseek`, `bnad_debugfs_read_regrd`, `bnad_debugfs_write_regrd`, `bnad_debugfs_write_regwr`, and release helpers.
- Register-space helpers: `BFA_REG_CT_ADDRSZ`, `BFA_REG_CB_ADDRSZ`, `BFA_REG_ADDRSZ`, `BFA_REG_ADDRMSK`, and `bna_reg_offset_check`.
- Debugfs registration uses `struct bnad_debugfs_entry`, `bnad_debugfs_files`, global `bna_debugfs_root`, and `bna_debugfs_port_count`.
- Public entry points are `bnad_debugfs_init` and `bnad_debugfs_uninit`.

## Control Flow
- `bnad_debugfs_init` lazily creates `/sys/kernel/debug/bna`, then a per-port `pci_dev:<pci_name>` directory, then files `fwtrc`, `fwsave`, `regrd`, `regwr`, and `drvinfo`.
- Firmware trace files allocate a fixed trace buffer at open time, call the BFA IOC debug collection functions under `bna_lock`, and expose the snapshot through `simple_read_from_buffer`.
- `drvinfo` allocates `struct bnad_drvinfo`, obtains IOC attributes synchronously, then asynchronously requests CEE and flash attributes using `bnad_cb_completion` and waits for completions while protected by `conf_mutex`.
- `regrd` write parses `addr:len`, validates and masks the register offset, allocates `bnad->regdata`, reads MMIO words under `bna_lock`, and subsequent reads drain/free that buffer.
- `regwr` write parses `addr:val`, validates the offset, and writes one MMIO word under `bna_lock`.
- `bnad_debugfs_uninit` removes the per-port directory, decrements the global port count, and removes the root when the count reaches zero.

## Dependencies
- Includes Linux debugfs/module support and `bnad.h`.
- Calls BFA/BNA helper APIs through `bnad->bna`: firmware trace, saved trace, IOC attributes, CEE attributes, flash attributes, register BAR access, and ASIC/device ID helpers.
- Uses `bnad_cb_completion` from `bnad.c` for async command completion.

## Integration Points
- `bnad_pci_probe` calls `bnad_debugfs_init` when the module parameter enables debugfs; probe/remove paths call `bnad_debugfs_uninit`.
- Debugfs file private data stores the `struct bnad *` supplied during file creation.
- Register reads/writes share `bnad->regdata` and `bnad->reglen` fields declared in `bnad.h`.

## Risks
- Register write access is exposed through debugfs and can directly alter device state; the validation only bounds address ranges, not semantic safety.
- `bnad->regdata` is shared per adapter, so concurrent `regrd` users can replace/free each other's buffers.
- Root creation and `bna_debugfs_port_count` are global and not protected by an explicit mutex in this file; concurrent probe/remove could race.
- `debugfs_remove` on a directory is used instead of recursive removal; correctness depends on debugfs behavior for containing files in the target kernel.
- Long waits in `drvinfo` open can block user reads if firmware/flash commands do not complete.

## Test/Build Signals
- Build signals include `CONFIG_DEBUG_FS` API compatibility and BFA helper symbol availability.
- Runtime tests should mount debugfs, confirm per-PCI directories/files appear and disappear on probe/remove, read `fwtrc`, `fwsave`, and `drvinfo`, and exercise valid/invalid `regrd`/`regwr` inputs.
- Safety tests should include concurrent readers/writers of `regrd`, adapter removal while files are open, and firmware command failure paths.
