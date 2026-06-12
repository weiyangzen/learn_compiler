# Research: sources/gcc/libstdc++-v3/src/c++11/sso_string.cc

## Purpose
This file defines the internal `__sso_string` wrapper used to expose the new small-string-optimized `std::string` representation across ABI boundaries. It is a core dual-ABI support type.

## Important APIs/Data Structures
The file locally redefines and then out-of-line defines a custom `struct __sso_string` containing a union with raw bytes and a real `std::string`. It provides default, copy, move, length-based, and `const std::string&` constructors, copy/move assignment, and a destructor, with static assertions verifying size and alignment match `std::string`.

## Control Flow
Most operations simply delegate to the underlying `_M_str`. The destructor explicitly runs `_M_str.~basic_string()`, and the conversion constructor from `std::string` is called out as the new-ABI side of the bridge corresponding to a COW-string definition elsewhere.

## Dependencies
The file forces `_GLIBCXX_USE_CXX11_ABI 1`, includes `<string>` and `<stdexcept>`, and requires dual-ABI support. It depends on exact layout compatibility between `__sso_string` and `std::string`.

## Integration Points
This wrapper is used by other compatibility files such as `cow-system_error.cc` to move string data across ABI-tagged and untagged interfaces. It is an internal ABI object, not a user-facing container.

## Risks
The static assertions make the central risk explicit: if `std::string` size or alignment changes, this bridge type becomes invalid. Manual destructor management over a union also means lifetime rules must remain tightly synchronized with the constructors and assignments.

## Test/Build Signals
Dual-ABI builds and ABI-layout assertions are the first line of validation. Runtime coverage should include copy/move behavior and interoperation with code paths that translate between COW and SSO string forms.
