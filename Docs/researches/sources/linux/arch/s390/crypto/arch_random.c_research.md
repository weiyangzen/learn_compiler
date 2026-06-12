# Research: sources/linux/arch/s390/crypto/arch_random.c

## Purpose
This file provides the minimal shared symbols behind s390 architectural random support. It does not generate randomness itself; instead it exposes the static-key availability flag and a counter that other code can consult or update.

## Important APIs/Data Structures
The important exported data are DEFINE_STATIC_KEY_FALSE(s390_arch_random_available) and atomic64_t s390_arch_random_counter, with the counter explicitly exported as a symbol. There are no functions or local structs.

## Control Flow
There is no runtime control flow in this file. Its behavior is entirely through data definition: other code may enable the static key or increment the counter when arch-random paths are used.

## Dependencies
It depends on static keys, atomics, the generic random framework interfaces, and asm/archrandom plus asm/cpacf declarations. The actual producers and consumers of these symbols live outside this file.

## Integration Points
The arch/s390/crypto Makefile builds this object unconditionally so the symbols are always available to the rest of the architecture. That makes it infrastructure for arch-random support rather than a standalone driver.

## Risks
Because the file is so small, the main risk is interpretive: reviewers may assume it implements randomness when it only supplies shared state. Correctness therefore depends on external code honoring the static key and counter semantics consistently.

## Test/Build Signals
Build signals are simple symbol availability and export. Runtime signals come from external users enabling the static key and changing the counter when arch-random is actually active.
