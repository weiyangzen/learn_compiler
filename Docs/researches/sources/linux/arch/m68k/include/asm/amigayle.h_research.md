# Research: sources/linux/arch/m68k/include/asm/amigayle.h

## Purpose
This header describes the Gayle chip found in later Amiga systems, especially for IDE and PCMCIA-style card interfaces. It defines the memory layout, register block, status bits, and a small IDE platform-data structure.

## Important APIs/Data Structures
The central type is `struct GAYLE` with `cardstatus`, `intreq`, `inten`, and `config` registers spaced on 4 KB boundaries. Access macros include `gayle`, `gayle_reset`, and `gayle_attribute`, backed by base-address constants such as `GAYLE_RAM`, `GAYLE_ATTRIBUTE`, `GAYLE_IO`, and `GAYLE_ADDRESS`. Important bit definitions are `GAYLE_CS_*`, `GAYLE_IRQ_*`, and `GAYLE_CFG_*`. `struct gayle_ide_platform_data` carries IDE base, IRQ-port, and explicit-ack requirements.

## Control Flow
There are no functions here. Consumers read card status, set interrupt enables, acknowledge IDE-related conditions, and program configuration bits such as voltage/speed indirectly through the defined registers and bit masks.

## Dependencies
The header depends on `linux/types.h`, `asm/amigahw.h`, and the Amiga Zorro-II virtual base definitions exposed there.

## Integration Points
It is shared by Amiga IDE support, PCMCIA/card handling, and board-specific setup that maps Gayle registers and programs acknowledgment behavior for A1200-style IDE.

## Risks
The file openly notes that some information was recovered by reverse engineering, so semantic certainty is lower than for fully documented silicon. Direct volatile register access also means incorrect bit use can affect both storage and card-detection paths.

## Test/Build Signals
Build signals are inclusion by Amiga IDE and PCMCIA code. Runtime signals are correct card detection, interrupt acknowledgment, IDE operation, and reset behavior on Gayle-equipped systems.
