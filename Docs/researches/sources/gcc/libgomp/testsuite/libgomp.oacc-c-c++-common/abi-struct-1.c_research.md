# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/abi-struct-1.c

## Purpose
This OpenACC testcase exercises aggregate argument and return ABI stability across OpenACC/OpenMP offload. It uses small kernels or API calls to pin down runtime diagnostics, callback payloads, ABI details, or async behavior that could regress independently of larger applications.

## Important APIs/Data Structures
Primary entry points or helpers are `rempty`, `rschar`, `rsshort`, `rsint`, `rslonglong`, `rsint_13`, `aempty`, `aschar`, and 5 more. Notable directives/constructs include `GCC optimize "-fno-inline"`, `omp declare target`, `acc declare create(empty_a)`, `acc routine`, `omp end declare target`, `omp target`, `acc serial`. Key data structures or declarations visible in the file are `typedef struct {} empty;`, `typedef struct {char a;} schar;`, `typedef struct {short a;} sshort;`, `typedef struct {int a;} sint;`, `typedef struct {long long a;} slonglong;`, `typedef struct {int a, b[12];} sint_13;`.

## Control Flow
Helper routines `rempty`, `rschar`, `rsshort`, `rsint`, `rslonglong`, `rsint_13`, and 6 more factor out reusable checks or kernels before `main` orchestrates the scenario. The usual pattern is: initialize host data, enter one or more OpenMP/OpenACC constructs, then validate observed values or runtime state and terminate via `abort()`/`assert()` on any mismatch.

## Dependencies
It depends on OpenACC runtime entry points from libgomp, and several files additionally require CUDA, HSA, HIP, or profiling headers supplied by the platform.

## Integration Points
The source integrates with libgomp's OpenACC runtime, the device plugin selected for the active accelerator, and the DejaGNU harness that drives expected success or failure modes.

## Risks
Many failures here are device- and plugin-specific, so the same source may expose bugs only on one accelerator family or only when particular runtime diagnostics are enabled.

## Test/Build Signals
The practical success signal is still conventional testsuite behavior: compile the file in its harness configuration and observe that all explicit runtime checks pass.
