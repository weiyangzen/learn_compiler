# Research: sources/linux/drivers/net/phy/mscc/mscc_macsec.h

## Purpose

This header defines the MACsec-specific register map, bit fields, enum values, and `struct macsec_flow` state used by `mscc_macsec.c`. It is the contract between the MACsec implementation and the underlying VSC8584 MACsec hardware blocks.

## Important APIs and Data Structures

- `MSCC_MS_MAX_FLOWS` sets the per-direction hardware flow capacity to 16.
- `enum macsec_bank` names hardware register targets: flow-control buffer, host/line MACs, processor banks, ingress MACsec, and egress MACsec.
- `enum mscc_macsec_destination_ports`, `enum mscc_macsec_drop_actions`, `enum mscc_macsec_flow_types`, and `enum mscc_macsec_validate_levels` encode classifier control values used in SAM flow control registers.
- `struct macsec_flow` combines kernel state and hardware state: list linkage, destination port, bank, index, association number, transform status, priority, RX/TX SA pointer union, match selectors, ethertype, and action flags.
- Register macros cover transform records, SAM match/mask/control tables, classification defaults, counter controls, MTU checks, block enablement, and interrupt status/enable fields.

## Control Flow

The header itself has no executable control flow, but its layout drives the flow programming sequence in `mscc_macsec.c`: allocate `struct macsec_flow`, select a `macsec_bank`, fill match/action fields, write SAM match and mask registers, program `MSCC_MS_SAM_FLOW_CTRL()`, optionally fill transform records using `MSCC_MS_XFORM_REC()`, and enable or clear entries through `MSCC_MS_SAM_ENTRY_SET1` and `MSCC_MS_SAM_ENTRY_CLEAR1`.

## Dependencies

It includes `<net/macsec.h>` for MACsec SA structures referenced by `struct macsec_flow`. It assumes Linux bit helpers such as `BIT()` and `GENMASK()` are available through the including compilation unit. The register names are consumed by `mscc_macsec.c` and interoperate with MAC and flow-control buffer definitions from neighboring MSCC headers.

## Integration Points

- `mscc_macsec.c` uses nearly every enum and register macro in this file to configure offload hardware.
- The `macsec_flow` structure is embedded into the `vsc8531_private` flow list managed by the main MSCC private state.
- Interrupt definitions such as `MSCC_MS_INTR_CTRL_STATUS_INTR_ENABLE()` and `MACSEC_INTR_CTRL_STATUS_ROLLOVER` are used by MACsec interrupt setup and handling.

## Risks

- Several macros are raw shifts without explicit masking on input values; callers must pass values already within hardware field width.
- `MSCC_MS_SAM_FLOW_CTRL_PROTECT_FRAME` and `MSCC_MS_SAM_FLOW_CTRL_REPLAY_PROTECT` both map to bit 16, relying on ingress/egress interpretation to avoid ambiguity.
- The crypto algorithm constants include AES-192, but the implementation only accepts 128-bit and 256-bit keys.
- The include guard closing comment names `_MSCC_PHY_MACSEC_H_` consistently, but consumers rely on external headers for generic bit helpers.

## Test and Build Signals

Build validation is primarily compile-time: missing or mismatched register macros will surface in `mscc_macsec.c`. Runtime confidence comes from exercising the MACsec callbacks that use the defined fields, especially flow allocation up to `MSCC_MS_MAX_FLOWS`, ingress SCI/AN matching, default control packet behavior, transform record programming, and rollover interrupt enable/status handling.
