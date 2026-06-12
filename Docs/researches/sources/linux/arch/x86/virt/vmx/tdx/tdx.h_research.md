# Research: sources/linux/arch/x86/virt/vmx/tdx/tdx.h

## Purpose
Defines TDX architectural constants and the Linux-side in-memory structures that `tdx.c` uses to describe TDMRs and TDX-usable memory. It is the local contract layer between the TDX ABI and the host implementation.

## Important APIs/Data Structures
- TDX leaf IDs such as `TDH_SYS_INIT`, `TDH_SYS_CONFIG`, `TDH_VP_ENTER`, and `TDH_MEM_PAGE_ADD`.
- `struct tdmr_reserved_area` and `struct tdmr_info`: packed representations of module-visible TDMR layout, including flexible reserved-area storage.
- `struct tdx_memblock`: kernel-only descriptor for a contiguous TDX-usable PFN range plus NUMA node.
- `struct tdmr_info_list`: metadata for the dynamically allocated array of variable-sized `tdmr_info` entries.
- Feature bits such as `TDX_FEATURES0_NO_RBP_MOD` and page type codes `PT_NDA` / `PT_RSVD`.

## Control Flow
This header has no executable logic. Its constants drive SEAMCALL selection, its alignment macros constrain memory layout fed to the TDX module, and its software-only structs organize boot-time discovery and later runtime lookups in `tdx.c`.

## Dependencies
- Includes `<linux/bits.h>` for bit definitions.
- Assumes surrounding headers provide types like `u64`, `DECLARE_FLEX_ARRAY`, list support, and TDX module argument definitions.

## Integration Points
- `tdx.c` uses the leaf constants for every TDH/TDX SEAMCALL wrapper.
- TDMR-building code depends on `TDMR_INFO_ALIGNMENT`, `TDMR_INFO_PA_ARRAY_ALIGNMENT`, and the flexible-array layout matching the TDX ABI.
- KVM-visible runtime helpers indirectly depend on these leaf IDs being correct.

## Risks
- Because the header mixes ABI-level constants with software-defined containers, accidental drift from the hardware specification would break host/module interoperability.
- The flexible array sizing rules are critical; under-allocation would corrupt reserved-area population.

## Test/Build Signals
- Compile-time only: correctness is mostly exercised when `tdx.c` builds and when TDX module calls succeed at boot/runtime.
- The alignment and packing annotations are explicit signals that layout compatibility, not just type safety, matters here.
