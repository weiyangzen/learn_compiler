# Research: sources/linux/drivers/pci/syscall.c

## Purpose
This file implements legacy `pciconfig_read` and `pciconfig_write` syscalls for direct PCI configuration-space access on architectures that expose them.

## Important APIs and Data Structures
- `SYSCALL_DEFINE5(pciconfig_read, bus, dfn, off, len, buf)` reads 1, 2, or 4 bytes from domain 0 PCI config space.
- `SYSCALL_DEFINE5(pciconfig_write, bus, dfn, off, len, buf)` writes 1, 2, or 4 bytes.
- Both use `pci_get_domain_bus_and_slot(0, bus, dfn)` and `pci_user_*_config_*()` accessors.

## Control Flow
Read first requires `CAP_SYS_ADMIN`, looks up the device in domain 0, dispatches by length to byte/word/dword config reads, copies the value to userspace, and drops the device reference. On error it attempts to write all-ones to the output buffer for compatibility with old userspace. Write requires `CAP_SYS_ADMIN` and passes `security_locked_down(LOCKDOWN_PCI_ACCESS)`, reads the user value, writes config space by width, maps config accessor failures to `-EIO`, and drops the device reference.

## Dependencies
The syscalls depend on PCI lookup helpers in `search.c`, PCI user config accessors, Linux capability checks, lockdown LSM checks for writes, and user-copy helpers.

## Integration Points
This is a userspace ABI for legacy tools. It overlaps functionally with sysfs config files and `/proc/bus/pci` style access but remains a syscall path on supported architectures.

## Risks
The interface only addresses domain 0, so it cannot target devices in other PCI segments. Reads do not check lockdown, while writes do. Error-path `put_user()` calls ignore their own failures because they are compatibility best-effort. Direct config writes can disrupt devices, so capability and lockdown checks are central.

## Test/Build Signals
Build signal is syscall table integration on architectures that wire these syscalls. Runtime signals include `-EPERM` without admin capability, `-ENODEV` for missing BDFs, `-EINVAL` for invalid lengths, all-ones read buffers on read errors, and successful byte/word/dword config access for domain 0 devices.
