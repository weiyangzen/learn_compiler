# Research: sources/gcc/libitm/aclocal.m4

## Purpose
Provides the generated Automake/Autoconf macro bundle used by libitm during bootstrap. Unlike `acinclude.m4`, this file mostly vendors standard Automake support so the configure machinery can expand assembly rules, dependency tracking, and conditional build logic.

## Important APIs/Data Structures
Key macros visible in the excerpt are `AM_AUTOMAKE_VERSION`, `AM_SET_CURRENT_AUTOMAKE_VERSION`, `AM_PROG_AS`, `AM_AUX_DIR_EXPAND`, `AM_CONDITIONAL`, and `_AM_DEPENDENCIES`. There are no runtime data structures; the file is a generated macro catalog that feeds `configure`.

## Control Flow
Macro expansion happens at autoreconf/configure generation time rather than at libitm runtime. `AM_PROG_AS` establishes assembler tool variables, `AM_CONDITIONAL` synthesizes `*_TRUE`/`*_FALSE` substitutions, and dependency macros probe how the active compiler emits header dependencies.

## Dependencies
Depends on Automake 1.15.1 and Autoconf 2.69 conventions, including variables such as `CC`, `CCAS`, `am_depcomp`, and `ac_aux_dir`. The assembly-heavy files in `config/*/sjlj.S` rely indirectly on this file because `AM_PROG_AS` and dependency rules decide how those sources are compiled.

## Integration Points
This file is part of the build bootstrap boundary rather than the runtime boundary. It integrates with `Makefile.in` generation, assembler compilation, and conditional inclusion of target-specific sources chosen by configure.

## Risks
Because it is generated, hand edits are likely to be overwritten and can diverge from the Automake version in use. A stale `aclocal.m4` can also encode assumptions about Autoconf/Automake versions that surface as confusing bootstrap failures instead of clear source-level errors.

## Test/Build Signals
Warnings about Autoconf version mismatch are explicit in the file and are the main first-line signal. If assembly or dependency tracking stops working during bootstrap, `AM_PROG_AS` and `_AM_DEPENDENCIES` expansion are prime suspects.
