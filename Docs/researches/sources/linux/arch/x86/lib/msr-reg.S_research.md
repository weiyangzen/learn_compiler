# Research: sources/linux/arch/x86/lib/msr-reg.S

## Purpose
Implements safe `rdmsr` and `wrmsr` helpers that marshal register state through a `u32 gprs[8]` array and convert MSR faults into `-EIO` instead of taking a fatal exception.

## Important APIs/Data Structures
- Macro `op_safe_regs` generates `{rdmsr,wrmsr}_safe_regs` for both 64-bit and 32-bit builds.
- Input/output array layout is documented as `gprs[eax, ecx, edx, ebx, esp, ebp, esi, edi]`.
- Uses `_ASM_EXTABLE` to catch the faulting MSR instruction and redirect to an error path.

## Control Flow
- Each helper saves callee-saved registers, loads operand registers from the array, executes `rdmsr` or `wrmsr`, then writes the post-instruction register state back to the array and returns zero.
- If the MSR instruction faults, the exception table redirects to a path that sets the return value to `-EIO` before storing state and returning.
- The 64-bit and 32-bit implementations differ in register-save mechanics but preserve the same logical ABI.

## Dependencies
- Includes linkage, errno, cfi, asm, and MSR headers.
- Export visibility is provided separately by `msr-reg-export.c`.

## Integration Points
- Used by code that needs recoverable MSR access without hard-failing on unsupported or faulting registers.
- Bridges the C-visible API in `asm/msr.h` to architecture-specific assembly.

## Risks
- Fault recovery correctness depends on exact exception-table placement around the MSR instruction.
- The unusual register-array ABI must stay synchronized with all callers and with both architecture variants.

## Test/Build Signals
- Built as `msr-reg.o` for x86.
- Practical validation comes from safe-MSR callers successfully handling unsupported MSRs via `-EIO`.
