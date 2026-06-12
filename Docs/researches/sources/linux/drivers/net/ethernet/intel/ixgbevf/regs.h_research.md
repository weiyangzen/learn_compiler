# Research: sources/linux/drivers/net/ethernet/intel/ixgbevf/regs.h

## Purpose
`regs.h` defines VF register offsets and register-array address macros for ixgbevf hardware access. It also defines RSS control bits and `IXGBE_WRITE_FLUSH()` for posted-write flushing through the VF status register.

## Important APIs/Data Structures
- Control/status and interrupt registers: `IXGBE_VFCTRL`, `IXGBE_VFSTATUS`, `IXGBE_VFLINKS`, `IXGBE_VTEICR`, `IXGBE_VTEIMS`, `IXGBE_VTEIMC`, `IXGBE_VTEITR()`, `IXGBE_VTIVAR()`, and `IXGBE_VTIVAR_MISC`.
- Rx ring registers: `IXGBE_VFRDBAL/H`, `VFRDLEN`, `VFRDH`, `VFRDT`, `VFRXDCTL`, `VFSRRCTL`, `VFRSCCTL`, `VFDCA_RXCTRL`.
- Tx ring registers: `IXGBE_VFTDBAL/H`, `VFTDLEN`, `VFTDH`, `VFTDT`, `VFTXDCTL`, `VFTDWBAL/H`, `VFDCA_TXCTRL`.
- Stats and RSS registers: `IXGBE_VFGPRC`, `VFGPTC`, byte counters, multicast count, `IXGBE_VFMRQC`, `IXGBE_VFRSSRK()`, `IXGBE_VFRETA()`.
- RSS bits such as `IXGBE_VFMRQC_RSSEN` and IPv4/IPv6 TCP/hash fields.

## Control Flow
The file contains only macros. Runtime control flow occurs in callers: reset writes `IXGBE_VFCTRL`, queue configuration programs descriptor base/length/head/tail registers, interrupt setup writes IVAR/EITR/masks, stats reads counter registers, and RSS setup writes key/RETA/MRQC registers.

## Dependencies
- Consumed through `vf.h`, which wraps raw access in `IXGBE_READ_REG`, `IXGBE_WRITE_REG`, and array access helpers.
- Depends on hardware definitions in `defines.h` for bit values used with these register offsets.

## Integration Points
- `ixgbevf_main.c` is the primary consumer for queue, interrupt, RSS, and stats register programming.
- `vf.c` uses control/status/link and queue registers for reset, stop, Hyper-V max frame programming, and link checks.
- `mbx.c` relies on mailbox registers from `mbx.h`, not this file, but shares the same register access wrappers.

## Risks
- Offset macros encode device ABI. Incorrect offsets can program the wrong queue or read the wrong counter.
- Array macros assume a fixed `0x40` queue stride or 4-byte RSS stride; callers must pass hardware queue indices, not necessarily netdev queue indices.
- `IXGBE_WRITE_FLUSH()` performs a read from `IXGBE_VFSTATUS`; callers use it to force posted writes visible before polling.

## Test/Build Signals
- Compile-time signal is successful use of the macros across ixgbevf sources.
- Runtime signals include queues enabling, interrupts firing, RSS distribution, accurate stats, and reset/link operations working without failed register reads.
