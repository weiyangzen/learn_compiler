# Research: sources/llvm-project/libcxx/include/__cxx03/__algorithm/unique_copy.h

## Purpose
`unique_copy.h` implements C++03 `std::unique_copy`, copying one representative from each consecutive equivalent run into an output range.

## Important APIs/Data Structures
It defines tag types `__reread_from_input_tag`, `__reread_from_output_tag`, and `__read_from_tmp_value_tag`, three corresponding internal `__unique_copy` overloads, and public `unique_copy(first,last,result[,pred])` overloads.

## Control Flow
The public algorithm selects a strategy from iterator categories and value-type compatibility. Forward inputs reread the previous kept input element, forward outputs of the same value type reread the previous output, and single-pass cases keep a temporary value to compare with the next input before writing.

## Dependencies
It depends on comparator helpers, iterator operations, iterator traits, conditional type selection, iterator-category and value-type traits, move utilities, and `pair`.

## Integration Points
The header serves `<algorithm>` and has to work for input iterators and output iterators that may be single-pass. Its tag dispatch avoids imposing stronger iterator requirements than the standard requires.

## Risks
The selected strategy must not reread single-pass iterators. Output overlap and proxy outputs can be subtle, and the temporary-value path requires copyability/assignability matching the input value type.

## Test/Build Signals
Build signals include instantiation for input, forward, and output iterator combinations. Test signals include one output per consecutive run, correct returned output iterator, support for custom predicates, and correct behavior with single-pass input streams.
