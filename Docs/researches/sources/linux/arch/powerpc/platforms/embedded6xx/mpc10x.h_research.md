# Research: sources/linux/arch/powerpc/platforms/embedded6xx/mpc10x.h

## Purpose
Centralizes MPC10x bridge constants, memory-map definitions, system-device identifiers, and function prototypes used by embedded6xx boards. It is the shared hardware contract for Linkstation, StorCenter, and related MPC10x-based platforms.

## Important APIs/Data Structures
Defines address-map bases such as `MPC10X_MAPA_ISA_IO_BASE` and `MPC10X_MAPB_CNFG_ADDR`, bridge register offsets for memory-bank control, and `enum ppc_sys_devices`. It also declares bridge helpers like `mpc10x_bridge_init()`, store-gathering toggles, `mpc10x_set_openpic()`, and AVR UART entry points.

## Control Flow
There is no runtime logic in the header, but its constants drive how board files initialize indirect PCI, map ISA IO/memory regions, and identify bridge-integrated peripherals. The prototypes also let board files call shared MPC10x and AVR utilities without duplicating declarations.

## Dependencies
Depends on consumers knowing the bridge family they target and on matching implementations elsewhere in the architecture tree. The encoded values are hardware-specific and assume the documented MPC10x register layout.

## Integration Points
Included by `linkstation.c`, `storcenter.c`, and `ls_uart.c`, where it supplies bridge mapping constants and AVR API declarations. It also forms part of the contract with any generic MPC10x bridge support code built outside this directory.

## Risks
Because many board files inherit their fixed addresses from this header, a bad constant can break PCI or IO mapping across multiple platforms at once. The mixed content of bridge definitions and board-UART declarations also increases the chance of hidden coupling.

## Test/Build Signals
Compile-time inclusion across the embedded6xx board files is the immediate signal. Runtime validation comes from correct PCI window setup, working OpenPIC routing, and functioning AVR-backed control paths on MPC10x systems.
