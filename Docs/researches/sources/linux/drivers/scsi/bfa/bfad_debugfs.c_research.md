# Research: sources/linux/drivers/scsi/bfa/bfad_debugfs.c

## Purpose
`bfad_debugfs.c` implements optional debugfs support for BFAD adapters. It creates `/sys/kernel/debug/bfa/pci_dev:<pci_name>/` entries for driver trace, firmware trace, saved firmware trace, register reads, and register writes.

## Important APIs/Data Structures
- `struct bfad_debug_info` is per-open file state, holding a debug buffer, private port pointer, and buffer length.
- File operations are defined for `drvtrc`, `fwtrc`, `fwsave`, `regrd`, and `regwr`.
- `bfad_debugfs_files[]` describes debugfs file names, modes, and fops.
- `bfad_debugfs_init()` creates the global `bfa` root, per-port PCI directory, and files.
- `bfad_debugfs_exit()` removes files, the per-port directory, and the root when the port count drops to zero.
- Register helpers use `BFA_REG_ADDRSZ()`, `BFA_REG_ADDRMSK()`, and `bfad_reg_offset_check()` to bound MMIO register access by ASIC family and register area.

## Control Flow
- Trace-file opens allocate `bfad_debug_info`; `drvtrc` points directly at `bfad->trcmod`, while `fwtrc` and `fwsave` allocate vmalloc buffers and ask the IOC debug APIs to populate firmware trace data under `bfad_lock`.
- Generic reads use `simple_read_from_buffer()` with the current buffer and fixed-size llseek.
- `regrd` writes parse `"addr:len"` from user data, allocate `bfad->regdata`, validate the register range, read `len` dwords from BAR0 under `bfad_lock`, and expose the captured buffer through subsequent reads.
- `regwr` writes parse `"addr:val"`, validate the address, and write one dword to BAR0 under `bfad_lock`.
- Release handlers free per-open state and vmalloc trace buffers; `regrd` data is freed after it has been read through.

## Dependencies
- Includes `linux/debugfs.h` and `linux/export.h`.
- Uses `bfad_drv.h` for BFAD structures, global `bfa_debugfs_enable`, trace module storage, PCI BAR mappings, and debugfs dentry slots.
- Includes `bfad_im.h` indirectly for shared BFAD declarations.
- Calls IOC debug helpers `bfa_ioc_debug_fwtrc()` and `bfa_ioc_debug_fwsave()`, BAR accessor `bfa_ioc_bar0()`, ASIC helpers, and MMIO `readl()`/`writel()`.

## Integration Points
- Core driver probe or port setup calls `bfad_debugfs_init(port)` when debugfs support is enabled.
- Port teardown calls `bfad_debugfs_exit(port)` to remove all debugfs dentries.
- The `bfad_s` object owns shared register-read state (`regdata`, `reglen`) and dentry file handles.
- Register access operates directly on the adapter's BAR0 mapping and is synchronized with the main BFAD spinlock.

## Risks
- `regwr` is intentionally powerful and can mutate hardware registers; access mode is owner-write only, but incorrect writes can destabilize the adapter.
- `regrd` stores `regdata` in `bfad_s`, not per-open state, so concurrent readers/writers can race or replace each other's data.
- `bfad_debugfs_lseek()` uses `debug->buffer_len`; register files opened through `bfad_debugfs_open_reg()` do not initialize that field, so llseek on register files is questionable.
- Firmware trace collection allocates buffers and calls firmware debug APIs during open; failures are mapped to `-ENOMEM` even for non-allocation BFA failures.
- Root dentry creation and port count updates are not guarded by an explicit mutex here; callers must serialize init/exit sufficiently.

## Test/Build Signals
- Build coverage should verify debugfs APIs and file operation signatures for the target kernel.
- Runtime checks should confirm directory/file creation when `bfa_debugfs_enable` is set and complete removal at last port exit.
- Manual debug tests can read `drvtrc`, `fwtrc`, and `fwsave`, read a safe register range via `regrd`, and validate invalid offsets are rejected.
- Concurrency tests should open/read/write `regrd` from multiple tasks to expose shared `bfad->regdata` races.
