# Research: sources/linux/drivers/misc/lkdtm/cfi.c

## Purpose

This file defines LKDTM tests for control-flow integrity. It checks forward-edge CFI by calling an indirect function pointer with a mismatched prototype and checks backward-edge protection by attempting to overwrite a stack return address.

## Important APIs/Data Structures

- `lkdtm_CFI_FORWARD_PROTO()` performs a valid indirect call and then an invalid prototype-cast indirect call.
- `lkdtm_CFI_BACKWARD()` attempts unchecked and checked return-address redirection using local labels.
- `set_return_addr_unchecked()` disables selected return protections where possible; `set_return_addr()` is the protected comparison case.
- `FRAME_RA_OFFSET` abstracts the frame-address slot that holds the return address for RISC-V versus other architectures.
- `__no_ret_protection` and `no_pac_addr()` handle arm64 PAC/SCS interactions for the unchecked helper.
- `cfi_crashtypes` registers the `CFI_FORWARD_PROTO` and `CFI_BACKWARD` LKDTM triggers.

## Control Flow

- Forward CFI first calls `lkdtm_increment_void()` through a matching `void (*)(int *)` pointer, then casts `lkdtm_increment_int()` to the wrong type and calls it through `lkdtm_indirect_call()`.
- If the mismatched call returns, the test logs failure and points to `CONFIG_CFI`.
- Backward CFI first verifies that the unchecked helper can redirect control from the `normal` label to `redirected`; if not, the mitigation test cannot proceed.
- It then attempts the same redirection through the normally protected helper. If control remains at `check_normal`, protection worked; if it reaches `check_redirected`, the test reports failure.
- The test reports expected configuration for arm64 PAC or shadow call stack, or warns when neither protection is enabled.

## Dependencies

- LKDTM core declarations, compiler support for labels as values, frame-address access, architecture page/PAC details, optional CFI, shadow call stack, and arm64 branch-protection target attributes.
- Behavior is highly compiler- and architecture-sensitive because it depends on stack frame layout and return-address protection.

## Integration Points

- LKDTM core invokes the registered crashtypes by name.
- Expected mitigation messages integrate with LKDTM's configuration reporting helpers.
- The file complements `bugs.c` by focusing specifically on control-flow defenses.

## Risks

- Return-address manipulation is intentionally hostile and can destabilize kernels without backward-edge protection.
- Compiler optimizations could inline, fold, or rearrange blocks despite noinline and volatile guards, changing test behavior.
- The helper must correctly locate the return address; wrong `FRAME_RA_OFFSET` or ABI changes can make the test inconclusive.
- Forward CFI expectations depend on `CONFIG_CFI` and compiler instrumentation being active for the target build.

## Test/Build Signals

- Build signal: LKDTM with `cfi.o` should expose `CFI_FORWARD_PROTO` and `CFI_BACKWARD`.
- Forward-edge success is a CFI trap or failure before the final `"survived mismatched prototype"` message.
- Backward-edge success logs that control flow stayed unchanged for the protected return path.
- Without PAC or shadow call stack, the backward-edge test warns that redirection survival may be expected.
