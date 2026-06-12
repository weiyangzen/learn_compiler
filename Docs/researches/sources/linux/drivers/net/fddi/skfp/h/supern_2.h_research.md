# Research: sources/linux/drivers/net/fddi/skfp/h/supern_2.h

## Purpose

`supern_2.h` is the hardware contract header for the AMD Supernet II and Supernet III FDDI chipset used by the SKFP driver. It names the FORMAC+ MAC registers, PLC/PLCS physical layer registers, descriptor layouts, status bits, interrupt bits, command opcodes, default timer values, and small translation macros needed by the hardware module and PCM/PLC code.

The file is not an algorithmic module; its value is in making raw adapter register space readable. It also normalizes Supernet III behavior under `PCI` by defining `SUPERNET_3` and `TAG`, so PCI builds compile the newer register and tag-mode paths.

## Important APIs/Data Structures

The main data structures are descriptor overlays:

- `union rx_descr` exposes a 32-bit receive status word as endian-sensitive bitfields plus raw `long i`.
- `union tx_descr` exposes the transmit descriptor control word as endian-sensitive bitfields plus raw `long i`.
- `union tx_pointer` models the non-tag-mode transmit pointer word.
- `struct tx_queue` is a small host-side queue node carrying a next pointer and packet memory offset.

The most important macro families are:

- Receive status masks such as `RX_MSVALID`, `RX_MSRABT`, `RX_FS_E`, `RX_FS_CRC`, `RD_STATUS`, `RD_LENGTH`, and frame type constants like `RD_FRM_SMT`, `RD_FRM_LLCA`, and `RD_FRM_MAC`.
- Transmit descriptor masks such as `TX_DESCRIPTOR`, `TD_C_MORE`, `TD_C_DESCR`, `TD_C_XDONE`, `TD_C_NFCS`, and `TX_POINTER_END`.
- FORMAC+ register addresses such as `FM_CMDREG1`, `FM_ST1U`, `FM_ST2L`, `FM_MDREG1`, `FM_MDREG2`, `FM_MDREG3`, `FM_FRSELREG`, and address filter registers `FM_AFCMD` through `FM_AFPERS`.
- FORMAC+ mode, status, and command bit definitions including `FM_MONLINE`, `FM_MDISRCV`, `FM_MPROMISCOUS`, `FM_ENNPRQ`, `FM_ENHSRQ`, `FM_BMMODE`, `FM_SRCVFRM`, `FM_SRNGOP`, `FM_IRESET`, `FM_ITR`, and queue lock commands.
- PLC register addresses such as `PL_CNTRL_A`, `PL_CNTRL_B`, `PL_INTR_MASK`, `PL_XMIT_VECTOR`, `PL_STATUS_A`, `PL_STATUS_B`, `PL_INTR_EVENT`, and `PL_LINK_ERR_CTR`.
- PLC state and interrupt bits such as `PL_PCM_START`, `PL_PCM_TRACE`, `PL_PCM_STOP`, `PL_PC_JOIN`, `PL_PCM_STATE`, `PL_PC0` through `PL_PC9`, `PL_PCM_CODE`, `PL_TRACE_PROP`, `PL_PCM_BREAK`, `PL_PCM_ENABLED`, `PL_TNE_EXPIRED`, and `PL_LE_CTR`.
- Timing constants `TP_C_MIN`, `TP_TL_MIN`, `TP_TB_MIN`, `TP_T_OUT`, `TP_LC_LENGTH`, `TP_LC_LONGLN`, `TP_T_SCRUB`, and `TP_NS_MAX`.
- Conversion helpers `MSTOBCLK(x)` and `MSTOTVX(x)` for mapping milliseconds into chipset time bases.

## Control Flow

This header has no runtime control flow, but it shapes control flow in the driver:

- Descriptor-processing loops in `hwmtm.c` test `BMU_*` bits from other hardware headers together with the receive and transmit masks defined here.
- Interrupt dispatch in the MAC and PLC layers decodes FORMAC status registers and PLC event registers using the `FM_*` and `PL_*` values from this file.
- PCM state changes in `pcmplc.c` write `PL_PCM_START`, `PL_PCM_TRACE`, `PL_PCM_STOP`, `PL_PC_JOIN`, `PL_LONG`, and loopback bits into `PL_CNTRL_B`.
- Register initialization code uses timer constants and PLCS control register constants to program the physical layer before PCM starts.

## Dependencies

`supern_2.h` depends on compile-time symbols that decide hardware generation and bitfield layout:

- `PCI` enables `SUPERNET_3` and `TAG`.
- `LITTLE_ENDIAN` selects bitfield ordering for descriptor unions.
- `MOT_ELM` enables Motorola ELM and Quad-ELM register variants.

It assumes common integer aliases such as `u_long`, `u_short`, and `u_char` are already available through the surrounding SKFP headers.

## Integration Points

This file is included directly by `hwmtm.c` and `pcmplc.c` in this work item. It is the bridge between driver logic and the adapter's documented register map:

- `hwmtm.c` uses `RD_LENGTH`, receive frame status masks, `TX_DESCRIPTOR`, FORMAC mode/status bits, and register numbers for queue programming.
- `pcmplc.c` uses PLC register numbers, PCM state bits, PLCS timing constants, link-state encodings, and interrupt event masks.
- Other SKFP headers such as `targethw.h`, `skfbi.h`, and `fplustm.h` provide board-level and BMU-level definitions that combine with this file's MAC/PHY definitions.

## Risks

The major risk is hardware ABI drift. A wrong bit definition can silently move the driver into the wrong MAC/PCM state, corrupt descriptor interpretation, or acknowledge the wrong interrupt.

The endian-sensitive descriptor bitfields are especially risky because C bitfield layout is compiler-dependent; this driver usually relies on raw masks for safer status-word handling. Another risk is duplicated or conditional definitions, for example PLCS control fields that differ under `MOT_ELM`, and Supernet III definitions that are enabled implicitly by `PCI`.

Timer constants are encoded as hardware two's-complement values, not natural milliseconds, so changing them without understanding the chipset clock domain can break PCM timing.

## Test/Build Signals

Build coverage should include the active Linux PCI configuration, which defines Supernet III behavior. Useful compile signals are missing macro errors in `hwmtm.c` and `pcmplc.c`, endian conversion warnings, and duplicate definition warnings under variant flags.

Runtime validation would come from successful adapter initialization, descriptor ring operation, PCM link establishment, and stable interrupt handling. Hardware tests should exercise receive frame status decoding, transmit completion, PLC BIST/revision reads, line-state changes, and LEM/link-error interrupts.
