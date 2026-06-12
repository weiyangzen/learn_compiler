# Research: sources/linux/arch/powerpc/sysdev/fsl_rio.h

## Purpose
Defines register offsets, window sizes, helper macros, shared state structs, and exported interfaces for Freescale RapidIO support.

## Important APIs/Data Structures
Important constants describe maintenance-window size, ATMU register offsets, and doorbell configuration bits. Shared structs include `rio_atmu_regs`, `rio_inb_atmu_regs`, `rio_dbell_ring`, `rio_port_write_msg`, `struct fsl_rio_dbell`, `struct fsl_rio_pw`, and `struct rio_priv`. The header declares exported globals such as `rio_regs_win`, `rmu_regs_win`, `rio_law_start`, `dbell`, and `pw`, plus APIs for RMU setup, port-write, doorbell, and messaging.

## Control Flow
No executable logic. It supplies the shape of RapidIO controller-private data and the function surface used by `fsl_rio.c` and RMU-related companion files.

## Dependencies
Depends on the generic RapidIO core types and `kfifo`.

## Integration Points
Shared across the Freescale RapidIO support stack, especially `fsl_rio.c` and RMU/doorbell/message-unit implementations.

## Risks
These definitions are hardware- and protocol-facing. Incorrect offsets or structure fields would break maintenance transactions, inbound memory windows, doorbells, or port-write delivery.

## Test/Build Signals
Build success comes from consistent declarations across the RapidIO sources. Runtime correctness is observed indirectly through working RapidIO enumeration, messaging, and doorbell/port-write handling.
