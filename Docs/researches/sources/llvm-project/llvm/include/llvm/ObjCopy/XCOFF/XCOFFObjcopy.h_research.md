# Research: sources/llvm-project/llvm/include/llvm/ObjCopy/XCOFF/XCOFFObjcopy.h

Source group: `group-006223-605db496d27b`
Grouped report: `Docs/researches/groups/group-006223-605db496d27b_research.md`

## `sources/llvm-project/llvm/include/llvm/ObjCopy/XCOFF/XCOFFObjcopy.h`
Purpose: declares XCOFF backend entry point. Important symbols: `xcoff::executeObjcopyOnBinary(const CommonConfig&, const XCOFFConfig&, object::XCOFFObjectFile&, raw_ostream&)`. Dependencies: forward declarations only. Integration role: generic objcopy dispatch hands XCOFF objects to this function. Risks/study notes: declaration lacks explicit ABI annotation, unlike some peer headers.
