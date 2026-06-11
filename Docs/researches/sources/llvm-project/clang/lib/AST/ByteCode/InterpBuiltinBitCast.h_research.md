# Research: sources/llvm-project/clang/lib/AST/ByteCode/InterpBuiltinBitCast.h

Source group: `group-004825-c6092493b605`
Grouped report: `Docs/researches/groups/group-004825-c6092493b605_research.md`

## `sources/llvm-project/clang/lib/AST/ByteCode/InterpBuiltinBitCast.h`
Declares the low-level bit-cast/memcpy entry points used by the interpreter and provides `swapBytes` for host-endian adjustment. The visible API is `DoBitCast`, two `DoBitCastPtr` overloads, `readPointerToBuffer`, and `DoMemcpy`.

Dependencies are intentionally narrow: `BitcastBuffer`, `Bits`, `Pointer`, `InterpState`, and `Context`. Integration role: this header is the public seam between opcode/builtin evaluation and the object-representation helpers in `InterpBuiltinBitCast.cpp`.

Risk/study note: the interface exposes very representation-specific operations, so callers must already understand `Bits`, target endianness, and interpreter pointer lifetimes. The `readPointerToBuffer(..., bool ReturnOnUninit)` signature suggests behavior that is not obviously exercised in the visible implementation.
