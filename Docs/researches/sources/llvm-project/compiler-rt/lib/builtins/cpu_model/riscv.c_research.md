# Research: sources/llvm-project/compiler-rt/lib/builtins/cpu_model/riscv.c

## Purpose
Implements RISC-V runtime CPU feature model storage and initialization for compiler-rt builtins.

## Important APIs/Data Structures
Defines feature group IDs and bit masks for RISC-V ISA extensions, plus hidden model state queried by compiler-generated feature dispatch.

## Control Flow
The code initializes feature state through platform/compiler mechanisms, groups extension bits, and exposes queryable data in a compact representation. Preprocessor guards keep it limited to RISC-V targets and supported build environments.

## Dependencies
Depends on `cpu_model.h` and target-provided RISC-V feature discovery facilities available in the compilation context.

## Integration Points
Integrated with RISC-V function multiversioning and any runtime dispatch that needs compiler-rt CPU feature knowledge.

## Risks
RISC-V extension naming and grouping evolve quickly; stale masks can misrepresent hardware. Initialization must be conservative when discovery is unavailable.

## Test/Build Signals
Build on RISC-V targets and verify hidden symbols. Runtime tests should compare feature bits against known ISA strings or OS-reported hardware capabilities.
