# Research: sources/linux/arch/powerpc/include/asm/hvcall.h

## Purpose
Defines the core PowerPC hypervisor-call numbers, flags, and return codes used by pSeries and related hypervisor interfaces. It is the shared ABI vocabulary for many low-level hypervisor wrappers.

## Important APIs/Data Structures
- `HVSC` is the raw hypervisor-call instruction encoding used in assembly contexts.
- `H_*` status codes cover success, retry, resource, parameter, privilege, and hardware-failure cases.
- Numerous bit definitions describe page mapping options, VPA registration flags, VASI states/signals, and hypervisor operation codes such as `H_PUT_TERM_CHAR`, `H_REGISTER_VPA`, `H_CEDE`, and `H_SEND_CRQ`.

## Control Flow
- This header mostly supplies constants rather than executable logic.
- Callers construct hcall arguments and interpret return statuses according to these macros.
- Retry behavior is driven by `H_BUSY`, `H_IN_PROGRESS`, and the long-busy range hints.

## Dependencies
- Used by many PowerPC hypervisor wrapper headers and source files.
- Assumes PowerPC Book3S/pSeries hypervisor semantics.

## Integration Points
- Console, VIO, VPA registration, TCE/IOMMU, page-table, interrupt, and partition-management code all depend on this shared opcode/return-code space.
- `guest-state-buffer.h` and other wrappers include it as a base ABI layer.

## Risks
- This is a central contract header; changing values would break many hypervisor-facing call sites.
- The namespace mixes operation numbers, flags, and return codes, so accidental misuse is possible without strict call-site discipline.

## Test/Build Signals
- Compile-time coverage is broad because many PPC hypervisor components include this header.
- Runtime verification is distributed across subsystem-specific hcall wrappers and integration tests.
