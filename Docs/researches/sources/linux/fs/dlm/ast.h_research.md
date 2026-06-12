# Research: sources/linux/fs/dlm/ast.h

## Purpose
Declares the DLM callback management interface implemented in `ast.c`.

## Important APIs/Data Structures
Declares `dlm_may_skip_callback`, `dlm_get_cb`, `dlm_add_cb`, `dlm_callback_start`, `dlm_callback_stop`, `dlm_callback_suspend`, and `dlm_callback_resume`. Types are forward-provided by DLM internal headers: `struct dlm_lkb`, `struct dlm_callback`, and `struct dlm_ls`.

## Control Flow
The header has no runtime control flow. It exposes callback allocation, delivery, workqueue lifecycle, and suspend/resume hooks to the rest of DLM.

## Dependencies
Depends on DLM internal type declarations and standard integer/boolean types included by callers.

## Integration Points
Included by lock and recovery code that needs to enqueue callbacks, and by `ast.c` for its own function declarations.

## Risks
Prototype drift would break DLM call sites or allow callback status/flag handling mismatches.

## Test/Build Signals
Compile-time signal is successful linkage of all callback users against `ast.o`.
