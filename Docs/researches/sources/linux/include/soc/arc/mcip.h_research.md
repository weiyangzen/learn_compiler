# Research: sources/linux/include/soc/arc/mcip.h

## Purpose
Defines ARConnect MCIP auxiliary-register commands, build-register layouts, and inline helpers for issuing MCIP operations. MCIP covers interprocessor interrupts, semaphores, debug control, global free-running counter access, and IDU interrupt distribution.

## Important APIs/Data Structures
Important definitions include MCIP auxiliary register numbers, command opcodes such as interrupt generate/ack/status, semaphore claim/release, GFRC read/set, and IDU mode/destination/mask commands. `struct mcip_cmd`, `struct mcip_bcr`, and `struct mcip_idu_bcr` model endian-sensitive bitfields. Inline helpers `__mcip_cmd()`, `__mcip_cmd_data()`, and `__mcip_cmd_read()` write command, data, and readback auxiliary registers.

## Control Flow
Callers encode a command and parameter into `ARC_REG_MCIP_CMD`; commands needing extra payload first write `ARC_REG_MCIP_WDATA`. Read commands issue the command and then read `ARC_REG_MCIP_READBACK`. Hardware capability is decoded through MCIP BCR structures and `mcip_idu_bcr_to_nr_irqs()`.

## Dependencies
Includes `<soc/arc/arc_aux.h>` for auxiliary register access and depends on `CONFIG_CPU_BIG_ENDIAN` to choose bitfield ordering. It relies on ARC MCIP hardware being present for the command model to be meaningful.

## Integration Points
Used by ARC SMP, interrupt, timer, and platform code that needs cross-core signaling or IDU common interrupt routing. The helpers are low-level building blocks and require higher-level code to provide locking where multi-step commands must be atomic.

## Risks
`__mcip_cmd_data()` notes that callers must lock around data-plus-command sequences. Bitfield layout is architecture- and endian-sensitive, so incorrect configuration can encode invalid commands. IDU interrupt count is exponent-encoded, which can be misread without `mcip_idu_bcr_to_nr_irqs()`.

## Test/Build Signals
Build signals include ARC platform code compiling with big- and little-endian bitfield layouts as applicable. Runtime signals include working IPIs, semaphore operations, GFRC reads, and correct IDU common interrupt configuration on MCIP-capable systems.
