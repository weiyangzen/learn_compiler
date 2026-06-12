# Research: sources/linux/include/linux/qed/qed_iov_if.h

## Purpose
`qed_iov_if.h` defines the SR-IOV hypervisor/PF control interface used to configure and manage child VFs from QED clients.

## Important APIs/Data Structures
- `struct qed_iov_hv_ops` is the sole interface table.
- Operations include VF count configuration, VF MAC assignment, VLAN assignment, VF config query, link-state override, spoof checking, rate limiting, and trust setting.

## Control Flow
When SR-IOV support is enabled, the PF-side client obtains these ops through protocol-specific structures such as `qed_eth_ops.iov`. The client configures the number of VFs, then applies per-VF policy updates such as MAC, VLAN, spoof, rate, trust, or link state. `get_config()` retrieves the kernel-facing `ifla_vf_info` view of a VF.

## Dependencies
It includes `qed_if.h`, which supplies `struct qed_dev` and networking-related types, including `struct ifla_vf_info` through its included headers.

## Integration Points
- Embedded conditionally in `qed_eth_if.h` under `CONFIG_QED_SRIOV`.
- Integrates PF management code with Linux netdevice VF configuration concepts.
- Uses common QED device handles and should be coordinated with common lifecycle operations.

## Risks
- VF IDs and function counts must be validated by implementations; the header only defines signatures.
- Policy changes can affect isolation and tenant safety, especially spoof check, trust, VLAN, and rate settings.
- Optional availability under SR-IOV config means callers must check pointers/configuration before use.

## Test/Build Signals
- Build with `CONFIG_QED_SRIOV` enabled and disabled.
- Runtime tests should cover VF creation/removal, per-VF MAC/VLAN, spoof/trust toggles, link-state changes, rate limiting, and config reporting.
