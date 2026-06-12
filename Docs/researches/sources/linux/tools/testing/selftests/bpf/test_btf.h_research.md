# Research: sources/linux/tools/testing/selftests/bpf/test_btf.h

## Purpose
This header centralizes raw BTF encoding macros used by BPF selftests. It lets tests express BTF records as integer arrays without repeating bit packing rules for type headers, integer metadata, members, enum values, tags, variables, arrays, and function prototypes.

## Important APIs/Data Structures
The file defines `BTF_END_RAW` as a sentinel and macro families such as `BTF_INFO_ENC`, `BTF_TYPE_ENC`, `BTF_INT_ENC`, `BTF_TYPE_INT_ENC`, `BTF_STRUCT_ENC`, `BTF_UNION_ENC`, `BTF_ARRAY_ENC`, `BTF_VAR_ENC`, `BTF_FUNC_PROTO_ENC`, `BTF_FUNC_ENC`, `BTF_DECL_TAG_ENC`, and `BTF_TYPE_TAG_ENC`. These macros encode fields expected by the kernel BTF loader, including kind, kind flag, vlen, name offset, type id, size, offsets, and linkage values.

## Control Flow
There is no runtime control flow. Inclusion expands macros into literal integer sequences. Tests supply offsets, types, sizes, and values; the macros pack them in the order expected by raw BTF blobs.

## Dependencies
The macros depend on BTF constants such as `BTF_KIND_INT`, `BTF_KIND_ARRAY`, `BTF_KIND_STRUCT`, and `BTF_MAX_VLEN` being visible to the including translation unit. The header itself has only an include guard and no includes.

## Integration Points
It is a low-level helper for BTF selftests that build intentionally valid or invalid raw BTF. Because it hides packing details, updates to BTF wire format or new BTF kinds can be reflected here and reused by test cases.

## Risks
Incorrect bit packing affects many tests at once and can make failures look like verifier or loader bugs. The macros do not validate inputs, so oversized vlen, bad offsets, or unsupported kind values are passed through to later BTF validation.

## Test/Build Signals
Build success means all referenced BTF constants are available. Runtime signals come from tests that include this header and submit the encoded arrays to BTF loading paths.
