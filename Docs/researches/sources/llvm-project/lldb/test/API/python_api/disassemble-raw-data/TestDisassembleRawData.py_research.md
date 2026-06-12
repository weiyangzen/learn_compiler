# Research: sources/llvm-project/lldb/test/API/python_api/disassemble-raw-data/TestDisassembleRawData.py

## Purpose

Use lldb Python API to disassemble raw machine code bytes

## Important APIs and Data Structures

Important test structures include classes `DisassembleRawDataTestCase`; functions `test_disassemble_raw_data`; and SB/API calls `GetCommandInterpreter`, `GetComment`, `GetControlFlowKind`, `GetInstructionAtIndex`, `GetInstructions`, `GetMnemonic`, `GetOperands`, `HandleCommand`, `SBAddress`, `SBCommandReturnObject`.

## Control Flow

The LLDB test harness instantiates the `TestBase` subclass, optionally builds local fixtures, creates targets or debugger objects, drives breakpoints or commands, and asserts SB API results. Test entry points include `test_disassemble_raw_data`.

## Dependencies

It depends on the LLDB Python module, `lldbsuite.test` harness utilities/decorators, and any adjacent source/YAML/JSON/Makefile fixtures named by the test. Decorator gates include `no_debug_info_test`, `skipIfRemote`.

## Integration Points

This file is discovered by the LLDB API test runner. It integrates with neighboring fixture files through `self.build()`, `getBuildArtifact()`, `SBFileSpec`, source line markers, yaml2obj outputs, or inline-test comments.

## Risks

Raw-instruction tests are sensitive to architecture, endianness, disassembler spelling, and byte-sequence validity. They avoid compiled fixtures but depend heavily on target triple support.

## Test and Build Signals

Passing signals are successful LLDB API test execution, valid targets or command results, expected breakpoints/events/values, and no unexpected Python exceptions. The test is explicitly structured to run without normal debug info where marked.
