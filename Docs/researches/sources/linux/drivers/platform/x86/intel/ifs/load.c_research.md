# Research: sources/linux/drivers/platform/x86/intel/ifs/load.c

## Purpose
This file loads, validates, and authenticates IFS firmware images. It verifies Intel microcode-style headers and metadata, then copies hashes and authenticates scan chunks into hardware-secured memory.

## Important APIs/Data Structures
`union meta_data` describes IFS metadata blocks. Static globals hold the current firmware header pointer, hash pointer, aligned test-image pointer, and completion for package authentication work. `find_meta_data()`, `image_sanity_check()`, `validate_ifs_metadata()`, and `scan_chunks_sanity_check()` form the validation pipeline.

## Control Flow
`ifs_load_firmware()` constructs `intel/ifs_<test>/<family>-<model>-<stepping>-<batch>.<suffix>`, requests firmware, verifies total size and microcode signature, sets hash/image pointers, and calls `scan_chunks_sanity_check()`. Generation 0 authenticates chunks per physical package by scheduling work on one CPU per package and waiting for completion. Newer generations use stride-aware invalidation and chunk table MSR writes with retry handling for interrupted authentication.

## Dependencies
The file depends on firmware loading, Intel microcode header helpers, CPU signature matching, MSR access, CPU topology, workqueues, completions, and IFS state from `ifs.h`.

## Integration Points
`sysfs.c` invokes `ifs_load_firmware()` when `current_batch` is written. `runtest.c` later consumes `ifsd->loaded`, `valid_chunks`, `chunk_size`, `max_bundle`, and `loaded_version` to execute SAF or SBAF tests.

## Risks
Firmware parsing uses strict size, metadata, alignment, image-number, and test-type checks; malformed images fail load. Static pointers refer to `fw->data` only during loading, so no later code should dereference them after release. Generation-specific authentication paths are sensitive to MSR error-code semantics and interrupt timing.

## Test/Build Signals
Useful runtime signals are successful `current_batch` writes, `image_version` reporting a revision, `loaded` becoming true, and absence of hash-copy or authentication error messages. Failure logs include exact firmware path and metadata/header validation reason.
