# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter/dex/debugger/dbgeng/utils.py

## Purpose
This file contains shared ctypes utilities, HRESULT constants, and error handling for the dbgeng wrapper modules.

## Important APIs/Data Structures
Constants include common HRESULTs (`E_NOINTERFACE`, `E_FAIL`, `E_EINVAL`, `E_INTERNALEXCEPTION`, `S_FALSE`) and `DEBUG_ANY_ID`. `WinError` carries an `hstatus`. `aborter(res, msg, ignore=[])` raises `WinError` for nonzero HRESULTs not explicitly ignored. `IID` and `IID_Data4_Type` model COM interface IDs. Pointer aliases `c_ulong_p` and `c_ulong64_p` reduce vtable signature noise.

## Control Flow
Wrapper modules call `aborter` after COM calls. Negative HRESULTs are converted to unsigned display form before being included in the error message.

## Dependencies
It depends only on `ctypes`.

## Integration Points
Every dbgeng wrapper imports this module for interface IDs, pointer aliases, constants, and HRESULT validation. It centralizes how COM failures become Python exceptions.

## Risks
The default `ignore=[]` is mutable, though this function does not mutate it. Error categorization is simple: all unexpected nonzero HRESULTs become `WinError`, so callers must know which HRESULTs are benign and pass them in `ignore`.

## Test/Build Signals
Signals are formatted `WinError` exceptions on failed COM calls and no exception when ignored HRESULTs such as `S_FALSE` are expected.
