# Research: sources/llvm-project/lldb/test/API/functionalities/vtable/main.cpp

## Purpose
Note that destructors generate two entries in the vtable: base object // destructor and deleting destructor. virtual ~Shape() = default; }; class Rectangle : public Shape { public: ~Rectangle() override = default; double Area() override { r

## Important APIs/Data Structures
- Functions: `Area`, `Perimeter`, `RectangleOnly`, `RectangleSpecific`, `main`.
- Declared data types: `NotVirtual`, `Rectangle`, `Shape`, `and`, `it`, `that`.
- Global/static data includes `Rectangle m_rect`; `Shape shape`; `Rectangle rect`; `NotVirtual not_virtual; // Shape is Shape`.

## Control Flow
- entry/function sequence includes `Area`, `Perimeter`, `RectangleOnly`, `RectangleSpecific`, `main`.
- `main` provides the process lifetime and source locations used by the Python test

## Dependencies
- No explicit include dependencies are present in this file.

## Integration Points
- Built by the same-directory Makefile/test harness when the associated Python LLDB API test calls `self.build()`.
- Source comments such as breakpoint markers and named functions are consumed indirectly by Python tests through file/line or symbol breakpoints.
- The inferior process behavior is designed to create debugger-visible stops, frames, variables, or diagnostics.

## Risks
- source marker comments and expected line tables must remain aligned with the Python test

## Test and Build Signals
- Contains `main`, so it is a standalone inferior program fixture.
