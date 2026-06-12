# Research: sources/linux/arch/mips/include/asm/sibyte/sb1250_smbus.h

## Purpose
This header names the SB1250 SMBus register fields and transaction encodings. It is the constant table that lets SMBus controller code express clock divisors, direct-drive bits, status flags, and start-command formats in hardware terms.

## Important APIs/Data Structures
The file exposes only macros. The main groups cover the clock-frequency register (`M_SMB_FREQ_DIV`, `K_SMB_FREQ_*`), control/status bits (`M_SMB_ERR_INTR`, `M_SMB_BUSY`, `M_SMB_ERROR`, input/output line state), start-command encoding (`M_SMB_ADDR`, `M_SMB_TT`, `K_SMB_TT_*`, `M_SMB_PEC`), data/extra registers, and the extended format fields enabled on later chip passes (`M_SMB_EXTEND`, `M_SMB_DFMT`, `M_SMB_AFMT`, `M_SMB_DIR`).

## Control Flow
There is no executable control flow, but consumers are expected to follow the transaction sequence implied by the macros: program clock divisor, compose command/data fields, start a transfer by combining address and transfer-type bits, then poll or handle interrupt/status bits. Compile-time feature checks decide whether later-pass fields such as extended command formatting, address formatting, and SCL input sampling are available.

## Dependencies
The header depends on `<asm/sibyte/sb1250_defs.h>` for generic bitfield helpers and on `SIBYTE_HDR_FEATURE(...)` predicates to expose pass-specific register semantics. It also assumes the controller implementation follows the register tables referenced in the comments for SB1250, BCM112x, and BCM1480.

## Integration Points
SMBus host controller code, board EEPROM readers, sensor access paths, and firmware-interface helpers can all build register values with these macros. The transfer-type and data-format constants are especially important integration points because they define the contract between generic SMBus operations and this controller’s start-command register layout.

## Risks
The pass-dependent sections are the main maintenance risk: code that assumes `M_SMB_EXTEND` or `M_SMB_DFMT` exists on all chips would be wrong for earlier steppings. Misprogramming address/data format bits can turn a valid SMBus command into a bus error or a write to the wrong device. The header also encodes “magic” divisor defaults for 400 kHz, 100 kHz, and 10 kHz operation, so consumers rely on those values being correct for the intended controller clock.

## Test/Build Signals
Build signal: successful compilation of Sibyte SMBus driver code across the relevant chip-feature combinations. Runtime signals are successful SMBus device enumeration, correct interrupt/status behavior, and correct data transfers for simple byte operations as well as extended-format transactions on later chip revisions.
