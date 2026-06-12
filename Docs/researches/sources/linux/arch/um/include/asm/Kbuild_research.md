# Research: sources/linux/arch/um/include/asm/Kbuild

## Purpose
- Lists which UML asm headers are satisfied by generic wrappers instead of custom architecture implementations.

## Important APIs/Data Structures
- Build-time object/rule declarations include `generic-y = bug.h`, `generic-y = compat.h`, `generic-y = device.h`, `generic-y = dma-mapping.h`, `generic-y = emergency-restart.h`, `generic-y = exec.h`, `generic-y = ftrace.h`, `generic-y = hw_irq.h`.

## Control Flow
- There is no runtime control flow here; Kbuild reads the listed `generic-y` or wrapper-generation declarations during header export.
- The resulting generated wrappers become visible to later compile steps whenever UML code includes the affected asm headers.

## Dependencies
- Most dependencies are architecture glue points: generic asm headers provide defaults, and this file narrows them for UML where needed.
- Build dependencies are expressed through `generic-y = bug.h`, `generic-y = compat.h`, `generic-y = device.h`, `generic-y = dma-mapping.h`, `generic-y = emergency-restart.h`, `generic-y = exec.h` rather than C includes.

## Integration Points
- Integration happens implicitly whenever generic kernel code includes the UML asm directory and picks up these overrides instead of another architecture's behavior.

## Risks
- Interrupt and event ordering matter; races around pending state, suspension, or asynchronous wakeups would likely manifest as lost or duplicated work.
- The main hazard is silent drift: a renamed object, section, or wrapper assumption can break the architecture build or produce subtle link-time layout regressions.

## Test/Build Signals
- Build inclusion is visible through `generic-y = bug.h`, `generic-y = compat.h`, `generic-y = device.h`, `generic-y = dma-mapping.h`, `generic-y = emergency-restart.h`, `generic-y = exec.h`, `generic-y = ftrace.h`, `generic-y = hw_irq.h`.
- The main signal is successful wrapper/header export during Kbuild processing; there is no runtime behavior to test here.
