# Research: sources/linux/arch/arm64/lib/kasan_sw_tags.S

## Purpose
This file provides the assembly thunk that reports software tag mismatches for tag-based KASAN/HWASAN-style instrumentation on ARM64.

## Important APIs/Data Structures
The exported symbol is `__hwasan_tag_mismatch`. The important data layout is the non-AAPCS caller-created 256-byte stack record described in the file comment, which holds saved registers and recovery state rather than a normal `pt_regs`.

## Control Flow
On entry the thunk creates an AAPCS-compatible environment by saving caller-preserved registers into the reserved stack area, setting up a frame pointer, and passing the link register in `x2` to `kasan_tag_mismatch`. After the C helper returns, it restores the original register image, pops the 256-byte structure, and returns to the instrumented caller.

## Dependencies
It depends on assembler support and on the external C routine `kasan_tag_mismatch`. Build inclusion is controlled by `CONFIG_KASAN_SW_TAGS` in [`sources/linux/arch/arm64/lib/Makefile`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/lib/Makefile).

## Integration Points
Compiler-generated tagging thunks call this entrypoint directly. The code also respects `CONFIG_SHADOW_CALL_STACK` by conditionally saving or skipping `x18`.

## Risks
The ABI bridge is the main risk: any mismatch between the compiler-emitted calling convention and this stack/register choreography will corrupt return state. Because the function runs in fault-reporting context, recursion and register preservation mistakes are especially damaging.

## Test/Build Signals
Signals are successful assembly under both shadow-call-stack configurations and correct KASAN tag-mismatch reporting without post-report register corruption.
