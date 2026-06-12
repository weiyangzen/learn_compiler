# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter-tests/lit.local.cfg

## Purpose
Local lit configuration for Dexter-based debuginfo tests.

## Important APIs/Data Structures
Uses `config.available_features`, `config.unsupported`, and `config.test_retry_attempts`.

## Control Flow
Lit marks the directory unsupported unless the `dexter` feature is available, and retries tests twice due to LLDB/lldb-dap spurious failures.

## Dependencies
Depends on parent lit feature discovery and Dexter availability.

## Integration Points
Controls whether all Dexter tests in this directory are runnable.

## Risks
Retries can hide nondeterminism; missing `dexter` disables the whole subtree.

## Test/Build Signals
Test signal is lit enabling Dexter tests and allowing up to two retry attempts.
