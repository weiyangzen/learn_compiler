# Research: sources/linux/drivers/net/ethernet/wangxun/libwx/wx_vf.h

## Purpose
`wx_vf.h` defines VF-visible register offsets, bit fields, mailbox-facing helper prototypes, and queue limits for Wangxun virtual function drivers.

## important APIs/data structures
The header defines VF control/status registers (`WX_VXSTATUS`, `WX_VXCTRL`), VF interrupt registers (`WX_VXICR`, `WX_VXIMS`, `WX_VXIMC`, `WX_VXITR`, `WX_VXIVAR`), VF Rx/Tx descriptor registers, RSS registers, and helper macros for descriptor buffer sizing. `struct wx_link_reg_fields` maps speed bits by MAC type. Function declarations expose VF reset, stop, MAC, multicast, unicast, VLAN, LPE, API negotiation, queue query, xcast, link state, firmware version, and link check operations.

## control flow
The header does not execute logic directly. It supplies the constants used by `wx_vf.c` and `wx_vf_lib.c` to reset VF hardware, map interrupts, configure rings, program RSS, and exchange mailbox commands with the PF.

## Dependencies
Users need `struct wx`, `struct net_device`, `bool`, and kernel bitfield helpers. The declared functions are implemented primarily in `wx_vf.c`; ring/RSS programming using the register macros is implemented in `wx_vf_lib.c`.

## integration points
`ngbevf_main.c` includes this header through the VF stack. `wx_vf_common.c` and `wx_vf_lib.c` rely on the register definitions for open/reset/configuration flows.

## Risks
Queue maxima are fixed at four in the shared VF header, while `ngbevf_type.h` constrains the listed ngbe VF driver to one queue. Consumers must clamp PF-reported queue counts before programming rings. Incorrect register constants here would affect all VF devices.

## test/build signals
A successful VF module build validates declarations against implementations. Runtime validation includes VF reset completion, MSI-X vector programming, Tx/Rx queue enablement, RSS indirection programming, and link speed decoding.
