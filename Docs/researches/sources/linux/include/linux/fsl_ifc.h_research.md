# Research: sources/linux/include/linux/fsl_ifc.h

## Purpose
`fsl_ifc.h` defines the Freescale Integrated Flash Controller register contract for NAND, NOR, and GPCM modes plus controller state and endian-aware MMIO helpers.

## Important APIs/Data Structures
The header provides version constants, bank count, CSPR/AMASK/CSOR fields, common event/error/clock masks, NAND command/address/FIR/opcode/status/ECC/control fields, NOR event/error/control fields, and GPCM event/error/status fields. Register maps include `struct fsl_ifc_nand`, `struct fsl_ifc_nor`, `struct fsl_ifc_gpcm`, `struct fsl_ifc_global`, and `struct fsl_ifc_runtime`. `struct fsl_ifc_ctrl` stores device, global/runtime registers, IRQs, lock, NAND state, version, bank count, wait queue, and endianness. APIs include `convert_ifc_address()`, `fsl_ifc_find()`, global `fsl_ifc_ctrl_dev`, and `ifc_in/out{8,16,32}()`.

## Control Flow
Platform/controller code maps IFC registers, configures chip-select timing/options, executes NAND/NOR/GPCM operations, handles events/IRQs, and uses endian-aware helpers for register access.

## Dependencies
It includes compiler, types, I/O, OF platform, and interrupt headers.

## Integration Points
NAND, NOR, GPCM, platform bus, interrupt handling, and device-tree discovery integrate through this controller header.

## Risks
Register offsets and endian mode are hardware-critical. IFC versions implement different bank counts. Wrong timing/ECC/opcode settings can corrupt flash data.

## Test/Build Signals
IFC controller and flash driver builds, boot-time controller discovery, NAND read/write/ECC/error paths, NOR/GPCM access, IRQ handling, and little/big-endian register tests are important.
