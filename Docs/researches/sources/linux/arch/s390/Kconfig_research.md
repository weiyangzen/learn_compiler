# Research: sources/linux/arch/s390/Kconfig

## Purpose
This file defines the s390 architecture’s Kconfig model: baseline architecture capabilities, compiler/assembler feature gates, processor-generation choices, memory and virtualization settings, and subsystem toggles such as appldata, hypfs, KASLR, and selftests.

## Important APIs/Data Structures
The important “API” here is the set of Kconfig symbols exported to the rest of the tree. Notable items from the listed sources include `S390`, `PGTABLE_LEVELS`, `ARCH_SUPPORTS_KEXEC_PURGATORY`, processor generation flags like `MARCH_Z10` through `MARCH_Z17`, tuning symbols, `RANDOMIZE_BASE`, `KERNEL_IMAGE_BASE`, `APPLDATA_BASE`, `APPLDATA_MEM`, `APPLDATA_OS`, `APPLDATA_NET_SUM`, `S390_HYPFS`, and the selftest toggles near the end of the file.

## Control Flow
The file first establishes baseline architecture characteristics and an extensive list of selected generic capabilities. It then defines processor-generation choices and tuning controls, followed by architecture-wide options such as command-line size, CPU count, scheduler topology, speculative-execution hardening, relocatable/KASLR behavior, memory-size limits, I/O subsystem options, virtualization knobs, and finally appldata/hypfs/selftest menus. Later Makefiles and source files consume these symbols to alter compilation, object selection, runtime feature availability, and ABI expectations.

## Dependencies
The file depends on compiler capability probes like `cc-option`, toolchain version checks, and numerous generic Kconfig menus. Several symbols explicitly gate the listed source files, especially the appldata modules and s390 build flags.

## Integration Points
This Kconfig file is the control plane for most other listed s390 files. `arch/s390/Makefile` consumes processor/tuning and expoline settings, `boot/Makefile` depends on relocation and compression choices, `appldata/Makefile` and its modules are gated by the appldata symbols, and `Kbuild` uses `CONFIG_ARCH_SUPPORTS_KEXEC_PURGATORY` and related toggles.

## Risks
Because the file is broad and declarative, the key risk is configuration mismatch: enabling a feature without matching toolchain or hardware support, or accidentally selecting conflicting ABI/build assumptions. Processor-generation and hardening options have particularly high impact because they directly alter emitted instructions and supported hardware floor.

## Test/Build Signals
The visible signals are menu availability, object selection, and compiler-probe success. Runtime signals include successful boot on the intended hardware generation, proper KASLR/relocatable behavior, appldata availability under `/proc/appldata`, and architecture selftests when enabled.
