# Research: sources/linux/drivers/net/ethernet/intel/ixgbevf/mbx.h

## Purpose
`mbx.h` defines the ixgbevf PF/VF mailbox register layout, status bits, message type bits, mailbox API revision enum, request opcodes, response word indices, and timeout defaults. It is the protocol contract used by `mbx.c` and the VF MAC operations in `vf.c`.

## Important APIs/Data Structures
- Register definitions: `IXGBE_VFMAILBOX`, `IXGBE_VFMBMEM`, PF mailbox register macros, and PF/VF interrupt masks.
- VF mailbox bits: `REQ`, `ACK`, `VFU`, `PFU`, `PFSTS`, `PFACK`, `RSTI`, `RSTD`, and `IXGBE_VFMAILBOX_R2C_BITS`.
- Message result bits: `IXGBE_VT_MSGTYPE_SUCCESS`, `FAILURE`, `CTS`, plus `IXGBE_VT_MSGINFO_SHIFT/MASK`.
- API versions: `enum ixgbe_pfvf_api_rev` from 1.0 through 1.7 plus unknown.
- Request opcodes: reset, MAC, multicast, VLAN, LPE, MACVLAN, API negotiation, queue query, RSS RETA/key, xcast mode, IPsec, link state, PF link state, and PF feature negotiation.
- Constants for permanent address message layout and mailbox init timeout/delay.

## Control Flow
This header has no runtime control flow. It provides symbolic constants that encode how runtime code composes mailbox messages and interprets PF replies. `vf.c` places opcodes in `msgbuf[0]`, often packs counts or flags into MSGINFO bits, and checks the success/failure/CTS bits defined here.

## Dependencies
- Includes `vf.h` for shared ixgbevf type context and forward declares `struct ixgbe_hw`.
- Used by `mbx.c`, `vf.c`, and any ixgbevf code that needs PF/VF mailbox protocol values.

## Integration Points
- `mbx.c` uses register and bit definitions to arbitrate and transfer mailbox messages.
- `vf.c` uses request opcodes and API revisions to negotiate capabilities and ask the PF for MAC, VLAN, RSS, queue, link, and feature state.
- `ixgbevf_main.c` indirectly depends on this protocol through MAC ops and mailbox ops.

## Risks
- API enum ordering is explicitly stable; inserting values in the middle would break PF/VF compatibility.
- Message bits share a word with opcodes and info fields, so callers must mask `CTS` and info bits before comparing responses.
- Register and bit constants are hardware ABI; accidental changes would cause silent PF/VF communication failures.

## Test/Build Signals
- Header correctness is signaled by successful compilation of `mbx.c` and `vf.c`.
- Runtime protocol signals include successful API negotiation, reset permanent-address response parsing, PF feature negotiation, and mailbox ACK/CTS behavior.
