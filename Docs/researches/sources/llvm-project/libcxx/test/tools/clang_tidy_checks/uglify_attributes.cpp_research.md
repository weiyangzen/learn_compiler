# Research: sources/llvm-project/libcxx/test/tools/clang_tidy_checks/uglify_attributes.cpp

## Purpose
Implements a clang-tidy check requiring implementation-reserved spellings for non-standard attributes in libc++.

## Important APIs/Data Structures
CPlusPlus23 reflection helpers, get_standard_attributes, isPretty matcher for clang::Attr, getUglyfiedCXX11Attr, getUglyfiedGNUAttr, getUglified, uglify_attributes constructor/register/check.

## Control Flow
The matcher selects attributes with non-ugly names that are not standard attributes for the active language mode. check diagnoses and, when possible, emits a replacement using __attr__ or reserved-scope spelling.

## Dependencies
Depends on clang-tidy APIs, AST attr APIs, utilities.hpp, <optional>, and C++20 constrained helper overloads.

## Integration Points
Registered as libcpp-uglify-attributes and run over libc++ code to preserve implementation-reserved spelling conventions.

## Risks
Attribute spelling and LangOptions fields differ by Clang version, hence the reflective CPlusPlus23 helper. FixIts are intentionally limited and may not handle using-attribute syntax.

## Test/Build Signals
Clang-tidy diagnostics/fixits and plugin compilation against multiple Clang versions are the signals.
