# Research: sources/llvm-project/lldb/include/lldb/DataFormatters/ValueObjectPrinter.h

## Purpose
Implements the orchestration object for printing a `ValueObject` according to `DumpValueObjectOptions`, summaries, synthetic children, and formatting rules.

## Important APIs/Data Structures
`ValueObjectPrinter` stores the root value object, stream, options, and most-specialized value. APIs include `PrintValueObject`, specialized value setup, root-name selection, value/location/decl printing, summary lookup, value/summary printing, object descriptions, child policy, child pre/postamble, max child count, child printing, one-line child printing, and object-description checks.

## Control Flow
Printing starts at `PrintValueObject`, chooses dynamic/synthetic specialization, decides whether to print value/summary/location/declaration, then prints children depending on depth, pointer policy, summary flags, and child caps.

## Dependencies
Uses `ValueObject`, `Stream`, `DumpValueObjectOptions`, `TypeSummaryImpl`, LLVM `Error`/`Expected`, and LLDB child-count/display types.

## Integration Points
Called by debugger commands and APIs that render variables, expression results, and child values.

## Risks
Many independent options interact; recursion depth, synthetic values, summaries, and hidden name/value flags can create surprising output if precedence changes.

## Test/Build Signals
Tests should cover root display, summary/value combinations, one-line children, pointer recursion, max children, object descriptions, and error propagation.
