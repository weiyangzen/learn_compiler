# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_smn.h

## Purpose

This header provides symbolic SMN address constants for the AMD GPU NBIO 6.1 block. It is an auto-style register definition include: consumers can use named macros instead of hard-coded hexadecimal addresses when accessing NBIO/PCIe-related registers through the SMN register access path.

The file is narrow in scope. It does not define register fields, bit masks, helper functions, or runtime logic. Its value is the mapping from descriptive NBIO/PCIe register names to fixed 32-bit SMN address values.

## Important APIs/Data Structures

The exported interface is a set of preprocessor macros:

- `smnCPM_CONTROL`: CPM control register address.
- `smnPCIE_CNTL2`, `smnPCIE_CONFIG_CNTL`, `smnPCIE_CI_CNTL`: PCIe control/configuration register addresses.
- `smnPCIE_PERF_COUNT_CNTL`: PCIe performance counter control address.
- `smnPCIE_PERF_CNTL_*`: performance event/control register addresses for different clock or traffic domains.
- `smnPCIE_PERF_COUNT0_*` and `smnPCIE_PERF_COUNT1_*`: paired performance counter data register addresses.
- `smnPCIE_PERF_CNTL_EVENT0_PORT_SEL` and `smnPCIE_PERF_CNTL_EVENT1_PORT_SEL`: event port selection register addresses.
- `smnPCIE_RX_NUM_NAK` and `smnPCIE_RX_NUM_NAK_GENERATED`: receive NAK counter/status register addresses.

The header guard `_nbio_6_1_SMN_HEADER` is the only structural wrapper. There are no C types, enums, structs, inline functions, or storage definitions.

## Control Flow

There is no executable control flow. Inclusion follows normal C preprocessor behavior:

1. The include guard prevents duplicate macro definitions in a translation unit.
2. If the guard is not already defined, the file defines all NBIO 6.1 SMN address macros.
3. The file ends after the final `#endif`.

Any runtime behavior comes from other code that includes this file and passes these addresses to AMDGPU register read/write helpers.

## Dependencies

This header has no `#include` dependencies and does not require external declarations to parse. Its practical dependencies are implicit:

- It depends on AMDGPU/NBIO consumers interpreting the macro values as SMN addresses, not MMIO register offsets or bit masks.
- It depends on the ASIC generation match being correct: these addresses are for NBIO 6.1 and should only be used where that register map applies.
- It depends on surrounding build configuration or include selection to pair this file with compatible register field headers when bit-level access is needed.

## Integration Points

The intended integration point is AMDGPU driver code that needs named NBIO 6.1 SMN addresses. Typical use is expected through low-level register access helpers that read or write SMN-indexed registers.

The macro naming convention aligns with other AMD generated register headers: `smn` identifies the SMN address space, followed by the hardware block/register name. This makes the file suitable for inclusion by NBIO implementation files, ASIC bring-up code, PCIe diagnostics, performance counter setup, or error/status paths that inspect PCIe NAK counters.

Because the file only exports address constants, integration is compile-time only. It does not introduce link-time symbols or runtime initialization ordering.

## Risks

- Address-space confusion is the main risk. These constants are SMN addresses; using them with helpers that expect another address space can access the wrong register.
- ASIC mismatch can cause incorrect hardware access if NBIO 6.1 constants are used on a different NBIO version.
- The header provides no masks or field definitions, so consumers must obtain bit layouts elsewhere. Incorrect pairing with unrelated field headers can silently corrupt register programming.
- Macro names are globally visible after inclusion. Naming is conventional for AMD register headers, but there is no namespace protection beyond the `smn` prefix.
- The permissive license block must remain intact if the file is copied or substantially reused.

## Test/Build Signals

Build signal is primarily preprocessor-level: any translation unit including this header should compile without additional includes because the file contains only macro definitions and a guard.

Useful validation signals include:

- Compiler success for AMDGPU files that include this header.
- No duplicate macro warnings when combined with adjacent NBIO register headers.
- Runtime hardware tests or driver logs from code paths that read PCIe control, performance counter, or RX NAK registers using these addresses.
- Register access review confirming each macro is used with SMN access helpers and only in NBIO 6.1-compatible paths.
