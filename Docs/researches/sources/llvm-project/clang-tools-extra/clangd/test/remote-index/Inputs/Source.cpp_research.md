# Research: sources/llvm-project/clang-tools-extra/clangd/test/remote-index/Inputs/Source.cpp

## Purpose

Provides the source fixture paired with the remote-index header.

## Important APIs and Data Structures

Includes `Header.h` and contains a minimal anonymous namespace marker.

## Control Flow

Remote-index tests parse/index this source to produce source-side references and compile command data.

## Dependencies

Depends on sibling `Header.h` and include path setup.

## Integration Points

Integrated into remote-index pipeline tests as the source translation unit.

## Risks

Removing the include or changing anonymous namespace content affects expected indexed refs.

## Test and Build Signals

Signals are remote-index tests that build an index containing both header and source data.
