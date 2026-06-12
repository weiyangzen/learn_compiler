# Research: sources/linux/drivers/tty/serial/zs.h

## Purpose
Defines the DECstation Z85C30 SCC driver's internal state structures, baud-rate conversion macros, register numbers, and bit masks for all relevant Zilog write/read registers. It is the hardware contract used by `zs.c`.

## Important APIs/Data Structures
Under `__KERNEL__`, `struct zs_port` represents one SCC channel and embeds `struct uart_port`, a backpointer to its `struct zs_scc`, clock mode, break/TX/modem state, and cached `regs[ZS_NUM_REGS]`. `struct zs_scc` represents one two-channel chip with two `zs_port` objects, a chip-wide spinlock, IRQ reference guard, and initialization flag. Public-style macros include `ZS_BRG_TO_BPS()` and `ZS_BPS_TO_BRG()` for converting between Z85C30 baud-rate-generator constants and baud rates.

## Control Flow
The header has no executable control flow. It determines driver behavior by providing cached register array dimensions, clock/baud conversion formulas, and bit names used by `zs.c` when loading registers, handling interrupts, enabling RX/TX, detecting modem changes, and reporting errors.

## Dependencies
The state structures require kernel types such as `struct uart_port`, `spinlock_t`, `atomic_t`, and `u8`, so inclusion order must provide those types. The register definitions are self-contained preprocessor constants matching the Zilog SCC register model.

## Integration Points
`zs.c` uses `ZS_NUM_REGS` for cached register programming, `struct zs_port`/`struct zs_scc` for all serial-core private state, and register bits such as `Rx_CH_AV`, `Tx_BUF_EMP`, `ALL_SNT`, `Rx_OVR`, `FRM_ERR`, `PAR_ERR`, `DCD`, `CTS`, `BRK_ABRT`, `RxENABLE`, `TxENAB`, `TxINT_ENAB`, `EXT_INT_ENAB`, and `BRKIE` throughout IRQ, termios, console, and modem-control paths.

## Risks
The macros encode raw hardware values without type checking. Incorrect bit definitions would directly break register programming or status interpretation. The baud conversion macros assume the clocking formula used by the Z85C30 BRG and must remain consistent with `zs.c` clock-mode handling. The structures are exposed only under `__KERNEL__`, so non-kernel consumers see only constants and conversion macros.

## Test/Build Signals
Build validation comes from successful inclusion by `zs.c` and correct availability of kernel types. Runtime validation is indirect: successful SCC reset/programming, expected baud rates from BRG constants, correct interrupt decoding from RR3/RR0/RR1 bits, and accurate modem/break/error reporting.
