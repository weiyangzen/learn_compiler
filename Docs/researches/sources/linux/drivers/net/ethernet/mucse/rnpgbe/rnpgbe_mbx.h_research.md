# Research: sources/linux/drivers/net/ethernet/mucse/rnpgbe/rnpgbe_mbx.h

## Purpose

`rnpgbe_mbx.h` declares the low-level Mucse mailbox register layout and transport functions used by firmware command code.

## Important APIs/data structures

- `MUCSE_MBX_FW2PF_CNT`, `MUCSE_MBX_PF2FW_CNT`, and `MUCSE_MBX_FWPF_SHM` define shared-memory offsets.
- `MUCSE_MBX_PF2FW_CTRL(mbx)` and `MUCSE_MBX_FWPF_MASK(mbx)` resolve per-board control/mask offsets stored in `struct mucse_mbx_info`.
- `MUCSE_MBX_REQ` notifies firmware of a PF request.
- `MUCSE_MBX_PFU` marks PF ownership of the mailbox buffer.
- Function declarations expose write/wait, init, and poll/read operations.

## Control flow

- This header has no runtime flow.
- `rnpgbe_mbx.c` implements the declared transport functions.
- `rnpgbe_mbx_fw.c` calls them under `hw->mbx.lock` to exchange structured firmware commands.

## Dependencies

- Includes `rnpgbe.h` for `struct mucse_hw` and mailbox state.
- Requires Linux `BIT()` through included kernel headers available to users of this header.

## Integration points

- Separates raw mailbox transport from firmware command formats in `rnpgbe_mbx_fw.h`.
- Uses base offsets populated by `rnpgbe_chip.c`, allowing one transport implementation for N500 and N210.

## Risks

- Macro offsets are hardware ABI and must match firmware expectations.
- `MUCSE_MBX_PF2FW_CTRL()` and mask macros hide that values are mutable fields, so initialization order matters.
- No maximum message size is declared here, leaving callers to match firmware struct sizes to the shared-memory window.

## Test/build signals

- Compile coverage should catch missing declarations between mailbox transport and firmware wrapper files.
- Runtime validation is indirect through successful firmware command send/receive operations.
