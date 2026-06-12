# Research: sources/linux/arch/powerpc/platforms/44x/machine_check.c

## Purpose
Provides 4xx-family machine-check decoding helpers for several CPU variants. These handlers are primarily diagnostic: they print a reason summary and clear machine-check status bits so execution can continue or higher-level logic can proceed.

## Important APIs/Data Structures
- `machine_check_4xx()`, `machine_check_440A()`, and `machine_check_47x()`.
- Uses `regs->esr`, `SPRN_MCSR`, and CPU-specific MCSR bit definitions such as `MCSR_IB`, `MCSR_DCSP`, `PPC47x_MCSR_GPR`.

## Control Flow
- Each handler inspects ESR first to distinguish instruction-synchronous checks from data or imprecise checks.
- For synchronous instruction checks, it clears `ESR_IMCP`.
- For 440A and 47x data-side checks, it reads `MCSR`, prints all matching error causes, flushes the I-cache if needed, and clears `MCSR`.

## Dependencies
- Trap/exception infrastructure, register definitions, and `flush_instruction_cache()`.

## Integration Points
- Called from architecture exception paths, not from board code directly.
- Shared by multiple 44x/47x platforms through unconditional Makefile inclusion.

## Risks
- Logging is coarse and recovery policy is minimal; it mainly diagnoses rather than repairs faults.
- Clearing MCSR unconditionally can discard evidence after first handling.

## Test/Build Signals
- Build signal is unconditional compilation in the 44x platform set, with 47x support gated by `CONFIG_PPC_47x`.
- Runtime signals are kernel log messages naming the decoded machine-check causes.
