# Research: sources/linux/drivers/char/mem.c

## Purpose
Implements the legacy memory-device major (`MEM_MAJOR`) and dispatches minor numbers such as `/dev/mem`, `/dev/null`, `/dev/zero`, `/dev/full`, `/dev/random`, `/dev/urandom`, and optionally `/dev/port`. The file is the central bridge between character-device opens and per-device file operations, plus the `mmap` rules for direct physical-memory access.

## Important APIs/Data Structures
- `read_mem()` / `write_mem()`: raw physical-memory access for `/dev/mem`, guarded by `valid_phys_addr_range()`, `page_is_allowed()`, and `xlate_dev_mem_ptr()`.
- `mmap_mem_prepare()`: validates PFN ranges, lockdown/range policy, cacheability, and installs `mmap_mem_ops`.
- `read_null()`, `write_null()`, `read_zero()`, `read_iter_zero()`, `write_full()`: core semantics for null/zero/full devices.
- `memory_open()`: minor-to-device dispatcher using `devlist[]`.
- `devlist[]`: maps minors to name, `file_operations`, extra `fmode`, and node mode.
- `mem_class`: class used to create `/dev/*` nodes for this major.

## Control Flow
- `chr_dev_init()` registers the `mem` char major, registers `mem_class`, creates one device node per populated `devlist[]` entry, and then calls `tty_init()`.
- Opening the major goes through `memory_open()`, which selects the minor-specific `file_operations` and optional `.open`.
- `/dev/mem` reads and writes walk page-by-page, validate policy per PFN, and stop early on signals or scheduler pressure.
- `/dev/mem` `mmap` goes through `mmap_mem_prepare()`, which validates address arithmetic, architecture policy, private/shared constraints, access protections, and remap action hooks.
- `/dev/null`, `/dev/zero`, and `/dev/full` bypass the physical-memory path and expose synthetic behavior through dedicated helpers.

## Dependencies
- Depends on core MM and VMA helpers (`mmap_action_remap_full`, `shmem_zero_setup_desc`, THP/shmem unmapped-area helpers).
- Pulls in RNG and printk-backed device operations via external `random_fops`, `urandom_fops`, and `kmsg_fops`.
- Uses security hooks such as `security_locked_down(LOCKDOWN_DEV_MEM)` and architecture hooks like `phys_mem_access_prot_allowed()`, `arch_has_dev_port()`, and `devmem_is_allowed()`.

## Integration Points
- Exposes `/dev/random` and `/dev/urandom` by wiring minors 8 and 9 to file operations defined in `random.c`.
- Creates the visible device nodes through the kernel device model rather than per-driver registration.
- Uses `iomem_get_mapping()` for `/dev/mem` opens so driver revocation can target a unified mapping.

## Risks
- `/dev/mem` and `/dev/port` are inherently dangerous; policy errors would expose privileged physical memory or I/O ports.
- `mmap_mem_prepare()` relies on multiple architecture and policy hooks; a weak or missing hook changes the security boundary.
- `/dev/zero` private mappings deliberately mark file-backed mappings anonymous, which is subtle and easy to regress.

## Test/Build Signals
- Built very early with `fs_initcall(chr_dev_init)`.
- Behavior is configuration-sensitive: `CONFIG_DEVMEM`, `CONFIG_DEVPORT`, `CONFIG_MMU`, `CONFIG_PRINTK`, and transparent hugepage settings materially change available devices and mmap semantics.
- No dedicated tests live in this file; integration confidence comes from boot-time device creation and shared subsystem behavior (`random.c`, TTY init, MM helpers).
