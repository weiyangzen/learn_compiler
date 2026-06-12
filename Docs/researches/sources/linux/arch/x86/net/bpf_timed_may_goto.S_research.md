# Research: sources/linux/arch/x86/net/bpf_timed_may_goto.S

## Purpose
This assembly file provides the x86-64 helper entry point `arch_bpf_timed_may_goto`, which bridges JIT-generated BPF code to `bpf_check_timed_may_goto`. It preserves the BPF calling context while invoking the kernel-side timing check and returns the result in the register convention expected by the JIT backend.

## Important APIs/Data Structures
- `SYM_FUNC_START(arch_bpf_timed_may_goto)` defines the exported callable symbol.
- `CALL_DEPTH_ACCOUNT` integrates the helper call with x86 call-depth accounting and speculation hardening conventions.
- The helper uses `%rbp` as the BPF frame pointer base and `%r10` as the incoming stack-depth offset to locate the timed-may-goto state block.
- `bpf_check_timed_may_goto` is the called C helper that performs the actual policy check.

## Control Flow
The function computes the address of the count/timestamp state by adding `%r10` to `%rbp`, then establishes a standard frame with `pushq %rbp` and `movq %rsp, %rbp`. It saves `%rax`, `%rdi`, `%rsi`, `%rdx`, `%rcx`, and `%r8`, moves the computed state pointer into `%rdi` as the first C argument, accounts for call depth, and calls `bpf_check_timed_may_goto`.

On return, it copies `%rax` into `%r10` because the JIT expects `BPF_REG_AX` to receive the result through the `%r10` mapping. It then restores the saved argument and return-value registers, tears down the frame with `leave`, and returns.

## Dependencies
- Depends on Linux symbol and export macros from `linux/export.h` and `linux/linkage.h`.
- Uses x86 speculation-control support from `asm/nospec-branch.h`.
- Relies on the C helper `bpf_check_timed_may_goto` being available with the expected ABI.

## Integration Points
- This helper is the concrete assembly target behind the 64-bit JIT backend's timed may-goto support.
- It relies on the register and frame conventions established by the x86-64 BPF JIT, especially `%rbp` for frame base and `%r10` for temporary/JIT-private state.
- It returns data in a backend-specific convention that the JIT understands rather than in plain BPF register terms.

## Risks
- The helper is tightly coupled to the JIT register mapping; a change in `%r10` or frame layout conventions would break it.
- It manually saves and restores volatile registers, so any omission would corrupt the BPF execution context.
- The no-ENDBR annotation and call-depth macro have to stay aligned with the kernel's control-flow-hardening expectations.

## Test/Build Signals
- The file is built as 64-bit text and declares a single function symbol, which is a clear build signal of its narrow purpose.
- Successful linkage requires `bpf_check_timed_may_goto` and the `CALL_DEPTH_ACCOUNT` macro path.
- Runtime validation is indirect: the 64-bit BPF backend advertises timed-may-goto support, and correct behavior depends on this helper preserving caller state and returning the expected result in `%r10`.
