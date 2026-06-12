# Research: sources/linux/drivers/acpi/ec_sys.c

## Purpose
This file exposes a debugfs interface for direct access to EC address space. It is a diagnostic/debug companion to `ec.c`, not a discovery or transaction engine on its own.

## Important APIs/Data Structures
- `acpi_ec_read_io()` and `acpi_ec_write_io()` implement bytewise file-backed reads and writes across a fixed 256-byte EC space.
- `acpi_ec_add_debugfs()` creates the per-EC debugfs tree and simple metadata files.
- Global state is limited to `write_support` and `acpi_ec_debugfs_dir`.
- It relies on the exported `ec_read()` and `ec_write()` helpers from `ec.c` and the exported `first_ec` pointer.

## Control Flow
- `acpi_ec_sys_init()` runs at module init. If `first_ec` already exists, it creates `debugfs/ec/ec0`.
- Reads from `io` iterate from the current file offset, call `ec_read()` for each byte, and copy results to userspace.
- Writes to `io` require `write_support=1`; the code pulls bytes from userspace and issues `ec_write()` byte by byte.
- `acpi_ec_sys_exit()` removes the whole debugfs subtree recursively.

## Dependencies
- Linux debugfs and VFS file operations.
- Userspace copy helpers `put_user()` and `get_user()`.
- `internal.h` for `struct acpi_ec` visibility and `first_ec`.
- The real EC implementation in `ec.c`.

## Integration Points
- Debug consumers can inspect the EC GPE number, global-lock usage, and raw EC bytes.
- The `io` file effectively forwards direct EC transactions to `ec.c`, so its behavior depends on the core EC driver being initialized and functional.

## Risks
- Raw write access is explicitly dangerous; incorrect writes can require reboot or battery removal, which is why `write_support` defaults off.
- The code hardwires `first_ec` even though comments note potential multi-EC support; additional EC devices would not get independent read/write paths here.
- Access is bytewise and synchronous, so large reads or writes can be slow and amplify EC timing issues.

## Test/Build Signals
- Build success requires debugfs support and the `ec.c` exports to resolve.
- Runtime validation is the presence of `debugfs/ec/ec0/{gpe,use_global_lock,io}` when an EC exists.
- Write-path behavior is gated by the `write_support` module parameter; failed writes with the default setting are expected.
