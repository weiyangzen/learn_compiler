# Research: sources/linux/drivers/clk/sunxi-ng/ccu_reset.c

## Purpose
This file implements the reset-controller operations for the SUNXI CCU framework, mapping reset IDs to MMIO register bits owned by the same CCU block.

## Important APIs/Data Structures
- `ccu_reset_assert()`, `deassert()`, `reset()`, and `status()` implement `struct reset_control_ops`.
- `ccu_reset_status()` inverts the hardware sense because the reset framework expects `0` for deasserted state.
- `ccu_reset_ops` is the exported reset-controller ops table.

## Control Flow
- Assert/deassert take the shared CCU lock, read the mapped register, and clear or set the reset bit.
- `reset()` performs assert, waits `10us`, then deasserts.
- `status()` reads the bit directly without locking and flips the polarity for the framework contract.

## Dependencies
- Linux delay, MMIO, and reset-controller APIs.
- Local `ccu_reset.h`.

## Integration Points
- Used by `ccu_common.c` when publishing reset controllers for every modern CCU descriptor in this subset.
- Reset maps are provided by the SoC-specific CCU implementation files.

## Risks
- The code assumes reset bits are active-low from the framework’s perspective and active-high in hardware-register terms; an inverted hardware block would require different logic.
- `status()` is unlocked, which is usually fine for a single bit read but can race with concurrent updates.

## Test/Build Signals
- Build signal is exported `ccu_reset_ops`.
- Runtime signals are successful reset assertion/deassertion for consumer devices and correct status polarity.
