# Research: sources/linux/drivers/s390/char/Kconfig

## Purpose
`drivers/s390/char/Kconfig` defines configuration switches for s390 character-device and console-oriented drivers. It controls locally attached 3270/3215 terminals, SCLP terminals and consoles, HMC drive access, ultravisor userspace API, tape, z/VM record readers/writers, VMCP, and unit record devices.

## Important APIs/Data Structures
This file is declarative Kconfig data rather than C API. Key symbols in the listed subset are `TN3270`, `TN3270_FS`, `TN3270_CONSOLE`, `TN3215`, `TN3215_CONSOLE`, `CCW_CONSOLE`, `SCLP_TTY`, `SCLP_CONSOLE`, `SCLP_VT220_TTY`, `SCLP_VT220_CONSOLE`, and `HMC_DRV`. Later symbols include `S390_UV_UAPI`, `S390_TAPE`, `VMLOGRDR`, `VMCP`, `VMCP_CMA_SIZE`, `MONREADER`, `MONWRITER`, and `S390_VMUR`.

## Control Flow
Kconfig evaluation derives build choices from architecture and subsystem dependencies. Terminal console symbols default to built-in where their base terminal support allows it. `HMC_DRV` can be built in or as module and selects `CRC16`. `CCW_CONSOLE` is automatically enabled when either 3215 or 3270 console support is selected.

## Dependencies
The symbols depend on platform features such as `S390`, `CCW`, `TTY`, `IUCV`, and subsystem support such as CRC16 or CMA. These choices are consumed by Makefiles and by conditional compilation in the corresponding drivers.

## Integration Points
`drivers/s390/char/Makefile` maps these symbols to object files such as `con3215.o`, `raw3270.o`, `con3270.o`, `fs3270.o`, and the composite `hmcdrv.o`. Kernel configuration UIs present the prompts and help text to users.

## Risks
Incorrect dependencies can expose drivers on unsupported builds or hide valid console paths. Defaults matter for early console availability on s390, so changing built-in defaults can affect boot diagnostics. `HMC_DRV` selects CRC16 because command parsing depends on it; dropping the select would create link or runtime failures.

## Test/Build Signals
Build signals include `olddefconfig` and allmodconfig coverage for s390, plus expected object selection in the generated build. Runtime signals are indirect: selected consoles should register at boot, `hmcdrv` should appear as a module or built-in when enabled, and disabled symbols should not compile their objects.
