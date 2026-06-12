# Research: sources/llvm-project/lld/test/ELF/lit.local.cfg

## Purpose
Configures the ELF test directory for LLVM lit by declaring recognized test suffixes and normalizing the SystemZ compression environment.

## Important APIs/data structures
- This file primarily exposes lit configuration data rather than program symbols; the relevant data structures are `config.suffixes` and `config.environment`.

## Control flow
- Lit loads this Python fragment for the ELF test directory, replaces the accepted suffix list, then conditionally sets `DFLTCC=0` when `config.host_triple` contains `s390x`.

## Dependencies
- Dependencies are limited to the lit runtime that imports this config file.

## Integration points
- Integrates with ELF symbol-table construction, dynamic-symbol filtering, local/global partitioning, and relocation creation.
- Integrates with LLVM lit discovery and per-directory environment setup before individual ELF tests run.

## Risks
- Local symbol handling affects `.symtab` ordering, `sh_info`, dynamic symbol exclusion, and relocation binding, which can regress without changing executable behavior.

## Test/build signals
- There is no direct `RUN:` pipeline in this fixture; the signal comes from parent tests that assemble or link it.
- Config changes are validated indirectly by running ELF lit tests on supported hosts, especially SystemZ.
