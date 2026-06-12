# Research: sources/llvm-project/flang/lib/Optimizer/Builder/Character.cpp

## Purpose
`Character.cpp` implements the `fir::factory::CharacterExprHelper` routines used by Flang lowering to represent, convert, allocate, copy, assign, slice, compare, and inquire Fortran `CHARACTER` values in FIR/MLIR. It bridges scalar `fir.char`, memory references to character storage, `fir.boxchar`, `fir.box`, and the `fir::ExtendedValue` variants used by lowering. It also provides helpers for character procedure tuples and character kind conversion.

## Important APIs and Data Structures
- `CharacterExprHelper` is the main facade. It stores a `fir::FirOpBuilder` and location and emits FIR/MLIR operations for character handling.
- Type classifiers and accessors include `isCharacterScalar`, `isArray`, `getCharacterType`, `getCharType`, `getCharacterKind`, `getCharacterOrSequenceKind`, `isCharacterLiteral`, and `hasConstantLengthInType`.
- Box conversions include `toExtendedValue`, `createEmbox`, `createEmboxChar`, `createUnboxChar`, `readLengthFromBox`, and `getLength`.
- Storage helpers include `materializeValue`, `createCharacterTemp`, `createTempFrom`, `getCharBoxBuffer`, `createElementAddr`, `createLoadCharAt`, and `createStoreCharAt`.
- Assignment and transformation helpers include `createCopy`, `createPadding`, `createLengthOneAssign`, `createAssign`, `createConcatenate`, `createSubstring`, `genSubstringBase`, `createLenTrim`, `createCharExtremum`, and `convertCharacterKind`.
- Character constants and code-point helpers include `createBlankConstantCode`, `createBlankConstant`, `createSingletonFromCode`, and `extractCodeFromSingleton`.
- Procedure tuple utilities include `extractCharacterProcedureTuple`, `createCharacterProcedureTuple`, and `getCharacterProcedureTupleType`.
- Key data containers are `fir::CharBoxValue`, `fir::CharArrayBoxValue`, `fir::ExtendedValue`, `fir::CharacterType`, `fir::BoxCharType`, `fir::BoxType`, `fir::SequenceType`, and MLIR `Value`/`Type`.

## Control Flow
- Type recovery starts by unwrapping refs, boxes, boxchars, and sequence types with local helpers `unwrapBoxAndRef` and `recoverCharacterType`; callers abort or assert if the resulting element is not a character type.
- `toExtendedValue` inspects a raw MLIR value and normalizes it into a `CharBoxValue` or `CharArrayBoxValue`. It extracts static extents from sequence types, unboxes `fir.boxchar` values, reuses `fir.emboxchar` operands when possible, materializes bare character values into temporaries, and requires a length value before returning.
- `createEmbox` moves from `CharBoxValue`/`CharArrayBoxValue` to `fir.boxchar`. It ensures the buffer is a memory reference, casts array storage to scalar character storage because `fir.emboxchar` is scalar, and converts the length to the builder character length type.
- Element addressing is done by reinterpreting `!fir.ref<!fir.char<kind,len>>` as a one-dimensional array of singleton characters and applying `fir.coordinate_of`. Loads and stores of individual character elements build on this.
- Character assignment first tries compile-time and SSA-value length equality. Length-one assignment uses a direct load/convert/store path. General assignment copies the minimum length and pads the destination remainder with blanks if lengths differ.
- Character copy uses `llvm.memmove` when source and destination kinds match, computing total bytes from kind bit size and count. If kinds differ, it emits `fir.char_convert`.
- Concatenation allocates a result temp, copies the left string, then loops over the right string to store remaining characters. Substring computes a one-based-to-zero-based base address and saturates reversed bounds to length zero.
- `createLenTrim` emits a reverse `fir.iter_while` loop over singleton character codes until it finds a non-blank, then computes the trimmed length.
- `createCharExtremum` selects the lexicographically minimum or maximum character among operands using `fir::runtime::genCharCompare`, tracks the largest result length, and assigns the chosen value into a new temp.
- `convertCharacterKind` prepares value operands as addressable storage, adjusts temporary size for narrower target kinds, emits `fir.char_convert`, and returns a converted `CharBoxValue`.

## Dependencies
- Local builder headers: `Character.h`, `DoLoopHelper.h`, `FIRBuilder.h`, and `Todo.h`.
- FIR dialect utilities: `FIROpsSupport.h`, `fir::AllocaOp`, `fir::StoreOp`, `fir::LoadOp`, `fir::CoordinateOp`, `fir::EmboxCharOp`, `fir::UnboxCharOp`, `fir::BoxEleSizeOp`, `fir::IterWhileOp`, `fir::CharConvertOp`, `fir::InsertValueOp`, and `fir::ExtractValueOp`.
- MLIR arithmetic and LLVM dialect operations, especially `arith::AddIOp`, `SubIOp`, `MulIOp`, `DivSIOp`, `CmpIOp`, `SelectOp`, and `LLVM::MemmoveOp`.
- Runtime character comparison is called through `fir::runtime::genCharCompare`.
- The builder kind map supplies character bit sizes and controls how many bytes are copied or converted.

## Integration Points
- Used by FIRBuilder conversions when passing between raw addresses, `fir.boxchar`, and character procedure tuples.
- Used by scalar assignment generation in `FIRBuilder.cpp` for character assignment semantics.
- Used by HLFIR tools for character variable length inquiries, raw/boxchar address materialization, and character kind conversions.
- `DoLoopHelper` is used for padding and concatenation loops, so loop insertion and induction variable behavior are shared with other builder code.
- Runtime and LLVM lowering depend on emitted `fir.char_convert`, `fir.box_elesize`, `fir.emboxchar`, `fir.unboxchar`, and `llvm.memmove` being type-consistent.

## Risks
- Several paths use assertions or fatal errors for unsupported shapes, descriptors, derived types, missing dynamic lengths, and non-character inputs; malformed lowering state can terminate compilation.
- Character arrays are partly supported, but array assignment is explicitly TODO and conversion of non-contiguous character arrays to scalars is not implemented.
- `createCopy` assumes memmove is valid for equal character kinds and uses kind byte width; incorrect kind-map data would corrupt character storage.
- `convertCharacterKind` returns the original source length even when target byte buffer size is scaled for narrower encodings, which is consistent with code-point length semantics but easy to misuse.
- `createSubstring` relies on caller-provided bounds and type conversion; off-by-one mistakes would surface as wrong FIR address/length pairs.
- Some operations materialize temporaries for bare values, which can affect lifetime and optimization if callers expected pure SSA values.

## Test and Build Signals
- Build coverage should include Flang FIR/HLFIR lowering tests that exercise character scalar assignment, dynamic-length characters, `fir.boxchar` calls, substring, concatenation, `LEN_TRIM`, character min/max intrinsics, and character kind conversion.
- Runtime/IR checks should verify same-kind assignment emits `llvm.memmove`, different-kind assignment emits `fir.char_convert`, and length mismatch emits copy plus blank padding.
- Important negative signals are new `TODO` or fatal-error hits for descriptors, derived length parameters, character array assignment, and non-contiguous character arrays.
- Since this file emits low-level FIR operations directly, `ninja check-flang` or equivalent FIR lowering tests are the relevant build signal rather than standalone unit tests.
