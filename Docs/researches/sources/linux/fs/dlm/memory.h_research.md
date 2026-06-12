# Research: sources/linux/fs/dlm/memory.h

## Purpose
This header declares DLM object allocation and release helpers.

## Important APIs/Data Structures
It declares initialization and teardown plus alloc/free functions for `dlm_rsb`, `dlm_lkb`, LVB buffers, `dlm_mhandle`, `writequeue_entry`, `dlm_msg`, and `dlm_callback`.

## Control Flow
There is no runtime flow in the header. It defines the allocation contract used after `dlm_memory_init()` and before `dlm_memory_exit()`.

## Dependencies
The declared types come from DLM internal headers and from lowcomms/midcomms type definitions.

## Integration Points
Included by lowcomms, midcomms, recovery, lock, AST, user, and module initialization paths to keep allocation policy centralized.

## Risks
Callers must match allocators and free functions exactly because some frees are RCU-delayed and some carry extra ownership cleanup.

## Test/Build Signals
Prototype mismatches show as build errors. Runtime signals include correct cache-backed allocation behavior and clean teardown after all DLM users have released objects.
