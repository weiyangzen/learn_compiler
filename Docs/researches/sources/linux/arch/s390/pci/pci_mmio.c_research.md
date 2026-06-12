# Research: sources/linux/arch/s390/pci/pci_mmio.c

## Purpose
Provides the s390-specific system calls that allow userspace to read or write PCI MMIO windows,
using either direct MIO instructions or a validated PFNMAP fallback path.

## Important APIs/Data Structures
Important pieces are the error logger `zpci_err_mmio()`, the MIO copy helpers
`__memcpy_toio_inuser()` and `__memcpy_fromio_inuser()`, the tiny inline instruction wrappers such
as `__pcistb_mio_inuser()` and `__pcilg_mio_inuser()`, and the syscall entry points
`SYSCALL_DEFINE3(s390_pci_mmio_write, ...)` and `SYSCALL_DEFINE3(s390_pci_mmio_read, ...)`.

## Control Flow
Each syscall first checks that zPCI support is enabled and that the access fits inside one page. If
MIO is available it streams directly between userspace and device memory with special-address-space
instructions; otherwise it validates the user VMA, resolves the PFN mapping, checks that the
physical address falls in the zPCI I/O range, copies through a kernel buffer when needed, and
handles user faults and cleanup on every exit path.

## Dependencies
Depends on MM/VMA helpers, PFNMAP walking, userspace copy routines, and the lower-level zPCI I/O
copy helpers defined elsewhere. It also uses s390-specific SACF/uaccess handling and inline PCI
load/store instructions.

## Integration Points
Integration points are explicit user ABI endpoints: userspace callers can access device MMIO through
these syscalls, while the file itself reuses common zPCI memcpy helpers and the MIO static key. It
is therefore both a syscall frontend and a thin policy layer over the architecture I/O primitives.

## Risks
Risks are significant because the code crosses userspace, MM, and device boundaries: page-crossing
accesses are forbidden, VM flags must be right, fault retry behavior must be correct, and non-MIO
fallbacks assume the mapping really belongs to zPCI. The comments also note a deliberate limitation
around devices without MIO support, currently justified by expected workload patterns.

## Test/Build Signals
Build signals are the two `SYSCALL_DEFINE3` declarations and the inline assembly for MIO access.
Runtime validation depends on real userspace MMIO callers and hardware-backed mappings rather than
any self-contained test in this file.
