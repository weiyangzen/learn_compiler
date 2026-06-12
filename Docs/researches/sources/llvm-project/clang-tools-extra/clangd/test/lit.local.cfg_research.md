# Research: sources/llvm-project/clang-tools-extra/clangd/test/lit.local.cfg

## Purpose

Provides local lit configuration overrides for the clangd test directory.

## Important APIs and Data Structures

The important data is local config assignments that constrain or customize tests in this subtree.

## Control Flow

Lit loads this after the parent config, applying local suffix, feature, or availability rules before collecting tests.

## Dependencies

Depends on LLVM lit's per-directory configuration loading.

## Integration Points

Integrated into the clangd test tree to tune behavior for this directory without changing global LLVM lit settings.

## Risks

Local changes can unexpectedly hide, require, or alter tests across the subtree.

## Test and Build Signals

Signals are lit test discovery showing the intended local configuration effect.
