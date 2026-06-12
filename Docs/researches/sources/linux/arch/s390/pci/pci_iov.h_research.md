# Research: sources/linux/arch/s390/pci/pci_iov.h

## Purpose
Declares the optional SR-IOV helper surface for s390 zPCI and provides no-op inline fallbacks when
SR-IOV support is disabled.

## Important APIs/Data Structures
The main APIs are `zpci_iov_remove_virtfn()`, `zpci_iov_map_resources()`, `zpci_iov_setup_virtfn()`,
and `zpci_iov_find_parent_pf()`. Under `!CONFIG_PCI_IOV` each one collapses to a stub so callers do
not need their own preprocessor guards.

## Control Flow
Control flow is declarative: callers always use the same interface, and the preprocessor decides
whether those calls resolve to real functions or inline no-ops. The enabled path lives in
`pci_iov.c` while the disabled path returns harmless defaults such as `0` or `NULL`.

## Dependencies
Depends on `linux/pci.h` and on the zPCI internal types referenced by the function signatures. The
header is deliberately narrow because most SR-IOV logic is delegated to generic PCI code.

## Integration Points
Its integration value is mainly compile-time hygiene: bus-management code can call SR-IOV helpers
unconditionally. That keeps the zPCI flow linear even when kernels are built without SR-IOV support.

## Risks
The chief risk is semantic drift between the real implementation and the disabled stubs; callers
must continue to treat `NULL` or success-with-no-effect as a valid disabled configuration. The
header also embeds zPCI internal type names without including their full definitions, so include
ordering matters.

## Test/Build Signals
Build signals are the `CONFIG_PCI_IOV` split and successful compilation of both enabled and disabled
configurations. There are no runtime tests in the header.
