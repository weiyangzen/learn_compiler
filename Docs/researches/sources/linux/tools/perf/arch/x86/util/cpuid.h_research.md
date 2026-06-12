# Research: sources/linux/tools/perf/arch/x86/util/cpuid.h

## Purpose

`cpuid.h` provides a small x86 CPUID helper for perf. It wraps the `cpuid` instruction in inline assembly while preserving the ABI-sensitive `ebx/rbx` register, and declares `get_cpuid_0()` for retrieving the vendor string and maximum basic CPUID leaf.

## Important APIs and Data Structures

The primary API is:

```c
static inline void cpuid(unsigned int op, unsigned int op2,
			 unsigned int *a, unsigned int *b,
			 unsigned int *c, unsigned int *d);
```

Inputs are CPUID leaf `op` and subleaf `op2`; outputs are EAX, EBX, ECX, and EDX through pointer arguments. The header also declares `void get_cpuid_0(char *vendor, unsigned int *lvl);`.

There are no custom data structures in this header.

## Control Flow

The inline assembly saves or redirects EBX/RBX, executes `cpuid`, captures register outputs, and restores the preserved register state. x86-64 moves `%rbx` through `%rdi` and exchanges it back after `cpuid`; 32-bit code pushes `%ebx`, executes `cpuid`, moves the CPUID EBX result to `%edi`, then restores `%ebx`.

## Dependencies

The helper depends on GCC/Clang-style inline assembly constraints and x86 CPUID instruction availability. The register preservation logic is specifically tied to PIC/GOT and stack-red-zone concerns described in the comment.

The declaration of `get_cpuid_0()` is implemented in `header.c`.

## Integration Points

`cpuid()` is used by x86 perf utility and test code to read vendor, family/model/stepping, Intel PT capability leaves, and hybrid CPU feature bits. In the listed files, `header.c` builds formatted CPUID strings from it and `intel-pt-test.c` probes Intel PT capability leaf 20.

## Risks

The inline assembly constraints are delicate. EBX/RBX must be preserved for position-independent code and for compiler-generated stack addressing. Register-clobber mistakes can produce miscompiles rather than simple test failures.

Because the function is inline and low-level, all callers must provide valid non-null output pointers. It also does not virtualize or handle per-CPU execution itself; callers needing CPU-specific CPUID values must set affinity first.

## Test/Build Signals

Build success across 32-bit and 64-bit x86 is an important signal for constraint validity. Runtime signals include correct vendor strings from `get_cpuid_0()`, correct feature bits in callers, and no crashes or corrupted state when compiled as PIC.
