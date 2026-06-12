# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-pciercx-defs.h

## Purpose
This header describes a selected subset of PCIe root-complex or endpoint configuration registers for Octeon PCIe RC blocks. Unlike the older PCI headers, it focuses on PCIe capability, link, slot, AER, and implementation-specific control registers exposed through typed bitfields.

## Important APIs/data structures
- `#define CVMX_PCIERCX_CFG*`: offset macros for named PCIe configuration registers such as command/status (`CFG001`), bus numbering (`CFG006`), memory windows (`CFG008`-`CFG011`), device and link capabilities/status (`CFG030`-`CFG040`), error status/control (`CFG070`, `CFG075`), and implementation-specific link/runtime knobs (`CFG448`, `CFG452`, `CFG455`, `CFG515`).
- `union cvmx_pciercx_cfg001`: command/status-style register with bus-mastering, memory/IO enable, parity/error reporting, and interrupt disable/status bits.
- `union cvmx_pciercx_cfg030`: PCIe device-control register with error enables, relaxed ordering, MPS, extended tag, phantom function, no-snoop, and MRRS fields.
- `union cvmx_pciercx_cfg031` and `cfg032`: link capability and link status/control fields including negotiated width, speed, ASPM, DLL active reporting, retrain, and common-clock controls.
- `union cvmx_pciercx_cfg034` and `cfg035`: slot and root-control/error-enable fields, including hot-plug/button/power indicators and system error enables.
- `union cvmx_pciercx_cfg040`: link-control-2 style register with target link speed, equalization and de-emphasis fields.
- `union cvmx_pciercx_cfg070` / `cfg075`: advanced error reporting status and mask/enable controls.
- `union cvmx_pciercx_cfg452`, `cfg455`, `cfg515`: implementation-specific link-management, filter/masking, and control flags beyond standard PCIe capability space.

## Control flow
There are no functions here; the intended programming flow is driven by the PCIe capability model:
1. Program command/status and bus-windowing registers (`CFG001`, `CFG006`, `CFG008`-`CFG011`) during initial RC setup.
2. Tune device-control parameters in `CFG030`, then inspect link capability/status through `CFG031`/`CFG032`.
3. Manage slot/root interrupt and presence behavior through `CFG034`/`CFG035`.
4. Adjust link speed/equalization with `CFG040` and implementation-specific controls like `CFG452`.
5. Detect and classify errors through `CFG070`, `CFG075`, and filter/mask registers such as `CFG455`.

## Dependencies
- Includes `<uapi/asm/bitfield.h>` and uses `__BITFIELD_FIELD(...)` instead of open-coded endian conditionals.
- Requires `uint32_t`.
- Assumes caller code already knows the base address for a given PCIe RC block; the `block_id` parameter exists in macros but does not change the offset in this file.

## Integration points
- PCIe host-controller initialization uses the bus-numbering, memory-window, and command/status unions.
- Link management and training logic reads/writes the link capability/status/control registers.
- Error handling integrates via the AER-related unions and vendor-specific filter controls.
- Hot-plug or slot-management code, if present on the platform, consumes the slot-control/status register fields.

## Risks
- `block_id` appears in the macro signatures but is ignored in the macro bodies, so callers must add the per-block base elsewhere; forgetting that would alias all ports to the same offsets.
- The nested `__BITFIELD_FIELD` style is concise but harder to inspect manually, increasing the chance of field misreads during maintenance.
- The file only exposes a subset of the config space, so code that assumes completeness may silently miss required registers.
- Several registers are implementation-specific (`CFG452`, `CFG455`, `CFG515`), which makes portability and semantic interpretation dependent on Octeon documentation not present here.

## Test/build signals
- Build signal: successful compilation depends on the bitfield helper header and correct macro expansion from `<uapi/asm/bitfield.h>`.
- Test signal: PCIe link bring-up should validate `CFG031`/`CFG032` negotiated speed/width and `CFG030` MPS/MRRS programming.
- Test signal: error-path testing should inject or observe AER conditions and confirm `CFG070` / `CFG075` behavior.
- Test signal: multi-port systems should verify that caller-side base-address selection correctly distinguishes blocks, since these macros themselves do not.
