# Research: sources/linux/arch/mips/include/asm/mach-loongson2ef/cs5536/cs5536_mfgpt.h

## Purpose
Declares machine-specific service entry points without implementing them here. The header defines the public contract for platform timer, reset, or firmware helpers supplied elsewhere in the architecture code.

## Important APIs/Data Structures
Declared or inline entry points: `setup_mfgpt0_timer()`, `disable_mfgpt0_counter()`, `enable_mfgpt0_counter()`.
Representative macros/constants: `_CS5536_MFGPT_H`, `MFGPT_TICK_RATE`, `COMPARE`, `MFGPT_BASE`, `MFGPT0_CMP2`, `MFGPT0_CNT`, `MFGPT0_SETUP`.
Direct dependencies pulled in by the header: `cs5536/cs5536.h`, `cs5536/cs5536_pci.h`.

## Control Flow
The runtime control flow lives in implementation files; this header documents the callable entry points and expected sequencing between registration, configuration, enablement, and teardown operations.

## Dependencies
Depends on matching implementations in platform source files and on any included type definitions used in the function signatures.

## Integration Points
Integration points are board setup code, platform devices, or drivers that invoke these services during initialization and shutdown.

## Risks
Prototype drift between declaration and implementation can cause subtle ABI or calling-convention bugs. Call ordering also matters when APIs represent stateful platform services such as timers or reset lines.

## Test/Build Signals
Build signal is clean linkage against the corresponding object files. Runtime signals come from the platform service behaving correctly when exercised by init code or drivers.
