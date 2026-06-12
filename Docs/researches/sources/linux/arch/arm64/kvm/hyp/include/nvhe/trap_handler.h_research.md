# Research: sources/linux/arch/arm64/kvm/hyp/include/nvhe/trap_handler.h

## Purpose
This header provides small register-access convenience macros and declares the nVHE host exception injection helper used by trap handlers.

## Important APIs/Data Structures
- Macros: `cpu_reg(ctxt, r)` and `DECLARE_REG(type, name, ctxt, reg)`.
- Declares `inject_host_exception(u64 esr)`.

## Control Flow
- The header itself has no control logic; it standardizes extraction of GPR values from `struct kvm_cpu_context` and exposes the exception injection entry point.

## Dependencies
- Includes `asm/kvm_host.h` for the CPU-context type.

## Integration Points
- nVHE trap handlers use these macros to decode host register arguments when emulating trapped host operations.

## Risks
- The `DECLARE_REG` macro intentionally creates a compile-time check symbol; misuse could be confusing if readers do not recognize the pattern.

## Test/Build Signals
- Build-time value is mostly type-safe macro expansion and consistent declaration of `inject_host_exception()`.
