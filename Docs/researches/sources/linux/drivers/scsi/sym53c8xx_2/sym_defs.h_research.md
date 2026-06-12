# Research: sources/linux/drivers/scsi/sym53c8xx_2/sym_defs.h

## Purpose
`sym_defs.h` defines low-level Symbios driver constants: driver version/name, chip feature flags, register layout, SCRIPTS instruction encodings, table formats, SCSI phase/message/status aliases, and utility macros used by firmware and host-interface code.

## Important APIs/Data Structures
`struct sym_chip` describes a supported chip by PCI IDs, name, burst/offset/divisor/probe characteristics, and `features` bitmask. `struct sym_reg` maps the controller MMIO register file, with bit definitions embedded beside each register. Small script table structures include `struct sym_tblmove` and `struct sym_tblsel`.

The header defines feature bits such as `FE_WIDE`, `FE_ULTRA*`, `FE_LDSTR`, `FE_RAM`, `FE_64BIT`, `FE_NOPM`, `FE_CRC`, `FE_DIFF`, `FE_C10`, and `FE_DAC`. It also defines SCRIPTS opcodes and builders such as `SCR_MOVE_*`, `SCR_SEL_*`, `SCR_COPY`, `SCR_REG_*`, `SCR_LOAD_*`, `SCR_STORE_*`, `SCR_JUMP`, `SCR_CALL`, `SCR_INT`, `WHEN`, `IF`, `MASK`, and SCSI phase constants.

## Control Flow
This header has no executable flow. Its macros generate the 32-bit SCRIPTS instruction words consumed by firmware templates and interpreted later by `sym_fw_bind_script`. Register offset macros (`REGJ`, `REG`) are used to form relocation entries and register-operation opcodes.

## Dependencies
It depends on common kernel/SCSI constants for messages and statuses through included context, plus `offsetof` and integer types. It must match actual NCR/Symbios/LSI hardware register layout and SCRIPTS processor encoding exactly.

## Integration Points
`sym_fw.h`, `sym_fw.c`, and firmware template headers use this file to encode script instructions and relocatable register references. Host-interface code uses `struct sym_chip` feature bits to select firmware and patch scripts. MMIO helpers elsewhere can cast or offset through `struct sym_reg` to access hardware registers.

## Risks
This is a hardware contract header; a wrong register offset or opcode bit breaks controller operation broadly. Feature bits gate firmware selection and patching, so reusing or renumbering bits is unsafe. The SCRIPTS macros rely on exact bit fields; changing them affects generated firmware arrays in subtle ways. `struct sym_reg` layout must not gain padding that changes offsets.

## Test/Build Signals
Build signals include successful compilation of all Symbios objects using these macros and no structure-offset assertion failures in dependent code. Runtime signals include correct chip feature detection, firmware selection, script relocation, SCSI negotiation, interrupts, and DMA transfers across narrow/wide, Ultra, load/store, and DAC-capable chip families.
