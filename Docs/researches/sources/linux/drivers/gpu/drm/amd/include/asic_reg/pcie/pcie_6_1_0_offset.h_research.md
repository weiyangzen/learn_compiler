# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/pcie/pcie_6_1_0_offset.h

## Purpose

This generated AMDGPU ASIC register header defines PCIe 6.1.0 register offsets and register base indices. It is a hardware address map, not executable logic. Consumers use the `reg*` constants with AMDGPU register I/O helpers and pair them with matching field-mask headers when composing or decoding PCIe register values.

## Important APIs/data structures

The exported API is a sequence of `regREGISTER` offset macros plus `regREGISTER_BASE_IDX` macros. Most base indices are `1`; the initial DXIO/PCS prime registers use base index `0`.

Major address blocks:

- `pcie_container_pcs0_pcie_lcu_pcie_pcs_prime_pcie_master_x1_xx16_pcs_prime_dir` at base address `0x11a08000` exposes DXIO hardware ID/linkage and MAC capability registers.
- `pcie_container_pcie0_pswuscfg0_cfgdecp` at base address `0x1a300000` exposes configuration-space style registers such as `COMMAND`, `STATUS`, lane error status, lane equalization controls, LTR capability, L1 PM substate capability/control, and margining capability.
- `pcie_container_pcie0_pswusp0_pciedir_p` at base address `0x1a340000` exposes port-side PCIe registers for requester ID, RX/TX credits, error injection, link-control state, link width/speed/equalization controls, save/restore, L1 substate controls, straps, and flow-control accounting.
- `pcie_container_pcie0_pciedir` at base address `0x1a380000` exposes common PCIe control, config, debug, RX/TX last-TLP tracking, performance counters, straps, PRBS diagnostics, software reset controls, clock/power-management controls, margin settings, HIP registers, lane error counters, and fenced SMU PCIe registers.

Representative register families include `regPCIE_LC_*` for link control and state, `regPCIE_RX_*` and `regPCIE_TX_*` for receive/transmit path state, `regPCIE_FC_*` for flow control, `regPCIE_PERF_*` for performance counters, `regPCIE_PRBS_*` for PRBS test counters/status, and `regSWRST_*` for software reset sequencing.

## Control flow

The file has no executable control flow. The implied hardware interaction flow is directed by consumers:

1. Select the correct register-access aperture from `*_BASE_IDX`.
2. Read capability, status, lane, link, and strap registers to discover PCIe state.
3. Program link, equalization, L1 PM, requester ID, RX/TX credit, reset, or debug registers using the corresponding offsets.
4. Poll status, state, performance, PRBS, lane-error, or last-TLP registers for training, diagnostics, and fault isolation.

The offset map is sparse and divided across multiple address blocks. Consumers must use named offsets rather than deriving neighboring addresses from register order.

## Dependencies

The only local dependency is the include guard `_pcie_6_1_0_OFFSET_HEADER`. This header is meant to be paired with PCIe 6.1.0 field-mask headers and AMDGPU register-access helpers that understand base indices. It does not include other files or define C types.

## Integration points

This header integrates with AMDGPU PCIe initialization, link training, ASPM/L1 substate handling, equalization setup, reset control, power management, error reporting, debug capture, and performance diagnostics for PCIe 6.1.0 hardware.

The base-index macros are an important integration point with the register I/O layer: DXIO/PCS prime registers are marked with base index `0`, while most PCIe configuration, port, and common registers are marked with base index `1`. The companion mask definitions provide bit layouts; this file only provides addresses.

## Risks

The offsets are IP-version-specific. Reusing them for another PCIe IP revision can target incorrect registers. Some names alias the same offset because they represent different halves or views of a shared register, such as `regCOMMAND`/`regSTATUS`, `regLATENCY`/`regHEADER`, and paired lane equalization controls; consumers must use the matching field masks for the intended view.

The header contains low-level controls for link speed/width, equalization, software reset, error injection, PRBS tests, credits, and power-management behavior. Incorrect writes can disrupt the PCIe link, hide errors, or leave hardware in a bad training/reset state. Base-index mistakes are also high risk because the same numeric offset interpreted through the wrong aperture can address unrelated hardware.

## Test/build signals

Compile coverage comes from AMDGPU code that includes this generated header for PCIe 6.1.0 support. Static validation should compare the offset and base-index pairs against the AMD register database and the matching shift/mask file.

Runtime signals include correct PCIe link discovery, stable link training at expected width and speed, functioning LTR and L1 PM substate configuration, meaningful lane error and PRBS counter reads, successful software reset sequences, valid RX/TX last-TLP diagnostics, and no regressions in PCIe error reporting or performance-counter access.
