# Research: sources/linux/include/dt-bindings/bus/ti-sysc.h

## Purpose
Defines TI sysc interconnect target-module bit fields and idle-mode constants for device-tree data.

## Important APIs/Data Structures
Macros cover OMAP2/OMAP4 SYSCONFIG bits, SmartReflex wakeup, DRA7 MCAN wakeup, PRUSS standby bits, and idle mode values `SYSC_IDLE_FORCE`, `SYSC_IDLE_NO`, `SYSC_IDLE_SMART`, and `SYSC_IDLE_SMART_WKUP`.

## Control Flow
DTS files use these constants in sysc binding properties; TI sysc driver code then programs module SYSCONFIG and idle behavior accordingly.

## Dependencies
Self-contained preprocessor binding definitions.

## Integration Points
Integrates TI interconnect/module DT descriptions with sysc driver register programming.

## Risks
Bit meanings vary by sysc type, so using the wrong family constant can program unsupported bits. Idle constants are binding ABI.

## Test/Build Signals
Build signals are DTS inclusion. Runtime signals include correct module reset, wakeup, standby, and idle-mode behavior.
