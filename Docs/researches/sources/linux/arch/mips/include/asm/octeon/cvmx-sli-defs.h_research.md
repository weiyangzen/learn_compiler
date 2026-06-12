# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-sli-defs.h

## Purpose
`cvmx-sli-defs.h` defines a small set of SLI/PCIe-related register layouts and one family-sensitive MSI receive address helper for Octeon chips that use the SLI block.

## Important APIs/data structures
- `CVMX_SLI_PCIE_MSI_RCV` expands to `CVMX_SLI_PCIE_MSI_RCV_FUNC()`, which returns a family-specific MSI receive CSR address.
- `union cvmx_sli_ctl_portx` models per-port control bits such as interrupt routing maps, completion waits, and read-only policy knobs.
- `union cvmx_sli_mem_access_ctl` contains timer and max-word controls for memory access behavior.
- `union cvmx_sli_s2m_portx_ctl` exposes `mrrs` and BAR/window-disable bits.
- `union cvmx_sli_mem_access_subidx` and `cn68xx` describe the subindex format used to select access mode, endian swizzling, merge behavior, and base address slices.

## Control flow
- The only code path in this header is `CVMX_SLI_PCIE_MSI_RCV_FUNC()`, which switches on `cvmx_get_octeon_family()` and further checks `OCTEON_CN78XX_PASS1_X` to choose between two hard-coded address constants.
- All other content is declarative: software reads or writes these CSRs using the unions as typed overlays.

## Dependencies
- Includes `uapi/asm/bitfield.h` for `__BITFIELD_FIELD`.
- Depends on Octeon model helpers `cvmx_get_octeon_family()` and `OCTEON_IS_MODEL()`.
- Requires `CVMX_ADD_IO_SEG()` from the includer context when associated address macros are used elsewhere.

## Integration points
- Platform PCIe/MSI code uses the MSI receive address helper when wiring interrupt delivery.
- SLI and DMA setup code uses these bitfields to configure inbound/outbound translation and port policy.

## Risks
- The MSI receive address helper bakes in family/revision knowledge; missing a new family or revision can route MSI accesses incorrectly.
- The `mem_access_subidx` layout differs on `CN68XX`, so generic code must not assume one base-address width.
- The bitfield-heavy style depends on consistent endianness and bitfield macro behavior.

## Test/build signals
- Build-time coverage is mostly inclusion and macro expansion, especially the `__BITFIELD_FIELD` nesting style.
- Functional validation would come from PCIe/MSI initialization and DMA mapping code paths; none were executed here.
