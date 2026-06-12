# Research: sources/linux/drivers/net/ethernet/intel/igbvf/regs.h

## Purpose
This header defines the VF-visible register offsets and register access macros used by the `igbvf` driver. It covers control/status, interrupt, Rx/Tx descriptor ring, receive address, VF stats, mailbox, and mailbox memory registers.

## Important APIs/Data Structures
There are no functions or structures. Important register definitions include `E1000_CTRL`, `E1000_STATUS`, `E1000_ITR`, interrupt cause/mask registers, `E1000_EITR`, `E1000_IVAR0`, `E1000_IVAR_MISC`, queue register macros such as `E1000_RDBAL(_n)` and `E1000_TDBAL(_n)`, stats registers such as `E1000_VFGPRC`, and mailbox registers `E1000_V2PMAILBOX(_n)` and `E1000_VMBMEM(_n)`.

The access macros are `er32`, `ew32`, `array_er32`, `array_ew32`, and `e1e_flush`, all based on `hw->hw_addr`.

## Control Flow
This file has no executable flow. It determines which memory-mapped locations other code reads/writes during reset, queue configuration, interrupt handling, stats updates, mailbox operations, and link checks.

## Dependencies
The macros assume a local variable named `hw` is in scope and points to `struct e1000_hw`. It is included by `vf.h`, making the register interface available to `vf.c`, `mbx.c`, `netdev.c`, and `ethtool.c`.

## Integration Points
`netdev.c` uses the queue, interrupt, DCA, and stats registers. `vf.c` uses control/status registers for reset and link information. `mbx.c` uses mailbox and mailbox-memory registers. `ethtool.c` uses selected registers for dumps and link settings.

## Risks
The access macros are convenient but implicit: they depend on a correctly named `hw` local and can be misused in scopes where that assumption is false. Register offsets and queue macro formulas must match VF hardware windows; errors can corrupt unrelated registers or silently break interrupt/ring setup. The mailbox memory macros use word offsets, so size bounds must be enforced by callers.

## Test/Build Signals
Build failures appear if macros are used without `hw` in scope. Runtime signals include correct register dump values, working queue head/tail programming, MSI-X vector assignment, stats counter reads, and mailbox transactions.
