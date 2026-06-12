# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/win_cdb-tests/lit.local.cfg.py

## Purpose

`lit.local.cfg.py` gates the Windows CDB debug-info test directory so it only runs when LLVM was configured in an MSVC environment.

## Important APIs/Data Structures

- `config.is_msvc` is the single feature flag used for support.
- `config.unsupported` is assigned to the negation of that flag.

## Control Flow

Lit executes this file during discovery. If `config.is_msvc` is false, every test in the directory is marked unsupported; otherwise the directory remains enabled.

## Dependencies

It depends on the parent site configuration defining `is_msvc`, and on the parent cross-project lit config setting up `%cdb` and Windows SDK environment pieces for actual tests.

## Integration Points

This file is the local switch for the CDB suite documented by the neighboring README. It lets the broader cross-project test suite include Windows-only debugger tests without failing non-MSVC hosts.

## Risks

A misdetected `is_msvc` value can either skip valid CDB coverage or expose non-Windows hosts to unsupported tests. The file does not independently check that `cdb.exe` is available.

## Test/Build Signals

On non-MSVC configurations, lit should report the directory unsupported. On MSVC configurations, any test failures should come from the tests themselves rather than this gate.
