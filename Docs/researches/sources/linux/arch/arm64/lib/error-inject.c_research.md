# Research: sources/linux/arch/arm64/lib/error-inject.c

## Purpose
This file provides the ARM64 error-injection helper that forces a probed function to return immediately to its caller.

## Important APIs/Data Structures
The only API is `override_function_with_return(struct pt_regs *regs)`, marked `NOKPROBE_SYMBOL`. It manipulates the captured register frame by replacing the current instruction pointer with the saved link register target.

## Control Flow
The function is called from the kprobes/error-injection infrastructure after a probe captures a function-entry register state. It rewrites the return path so that once the exception unwinds, execution skips the probed function body and resumes at the original caller.

## Dependencies
It depends on `<linux/error-injection.h>` and `<linux/kprobes.h>`. Its object is built only when `CONFIG_FUNCTION_ERROR_INJECTION` is enabled in [`sources/linux/arch/arm64/lib/Makefile`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/lib/Makefile).

## Integration Points
This is a narrow architecture hook used by generic kernel fault/error injection facilities. The `NOKPROBE_SYMBOL` annotation prevents recursive probing of the helper itself.

## Risks
The risks are small but high impact: writing the wrong return PC or probing the helper would destabilize control flow immediately. Because it operates on raw exception state, there is no safety net beyond the kprobes contract.

## Test/Build Signals
Build signals are straightforward conditional compilation and symbol visibility. Runtime validation comes from function error-injection tests that confirm a target function is bypassed and the system remains probe-safe.
