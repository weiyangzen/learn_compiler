# Research: sources/gcc/libgomp/atomic.c

## Purpose
This file provides the fallback implementation for OpenMP `atomic` regions when the target lacks a native atomic sequence for the required mode.

## Important APIs/Data Structures
The API surface is just `GOMP_atomic_start` and `GOMP_atomic_end`, backed by a single static `gomp_mutex_t atomic_lock`.

## Control Flow
Entering a fallback atomic region locks the global mutex; leaving unlocks it. If the target mutex type cannot be statically zero-initialized, a constructor runs `gomp_mutex_init` before any user code executes.

## Dependencies
It depends on `libgomp.h` for `gomp_mutex_t`, `gomp_mutex_lock`, `gomp_mutex_unlock`, and the `GOMP_MUTEX_INIT_0` configuration macro.

## Integration Points
Compiler-generated atomic fallback code enters through these symbols. The implementation is intentionally runtime-global rather than per-variable, so it provides correctness only within libgomp-mediated atomic directives.

## Risks
The file documents an important semantic limitation: this lock does not make arbitrary non-OpenMP accesses globally atomic. It also serializes all fallback atomics through one mutex, so performance can degrade sharply under contention.

## Test/Build Signals
Build signals are straightforward compilation against the target mutex backend. Runtime validation should confirm mutual exclusion for fallback atomic regions and constructor-based initialization on targets without zero-init mutexes.
