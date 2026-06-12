# Research: sources/linux/arch/arm/include/asm/text-patching.h

## Purpose
This header defines ARM architecture support for `text-patching`. In this slice it acts as a contract file: it groups ARM-specific constants, inline helpers, declarations, or lightweight data-structure definitions that other ARM code includes to implement the subsystem.

## Important APIs/Data Structures
Important interfaces declared or encoded here include `patch_text`, `__patch_text_real`. Compile-time constants/macros such as `_ARM_KERNEL_PATCH_H` and any additional labels or exports none in this file are the main data-bearing surface from this file.

## Control Flow
Control flow here is mostly inlined or delegated. Callers include this header and then branch through helpers such as `patch_text`, `__patch_text_real`; compile-time conditionals `#ifndef _ARM_KERNEL_PATCH_H` choose alternative definitions for CPU class, MMU state, SMP state, or ABI mode.

## Dependencies
This file has no explicit `#include` list in the local source, so its dependencies are mainly the assembler/C context that includes it plus preprocessor gates `#ifndef _ARM_KERNEL_PATCH_H`.

## Integration Points
This file integrates with the rest of ARM support by providing interfaces like `patch_text`, `__patch_text_real` and compile-time constants included by other source files. Its impact is usually architectural rather than standalone: the downstream behavior shows up where higher-level MM, trap, SMP, signal, VFP, or vDSO code expands it.

## Risks
Key risks here come from architecture-specific constants and inline behavior. Changes to `_ARM_KERNEL_PATCH_H` or `patch_text`, `__patch_text_real` can cause subtle ABI, MMU, trap, or CPU-mode regressions, and preprocessor gating via `#ifndef _ARM_KERNEL_PATCH_H` increases the chance that rare configurations behave differently from the common build.

## Test/Build Signals
Test and build coverage is mostly indirect: this file is validated when dependent ARM code compiles and when runtime paths using `_ARM_KERNEL_PATCH_H` behave correctly under the relevant configuration matrix. Sparse coverage is likely for rarely enabled conditional branches.
