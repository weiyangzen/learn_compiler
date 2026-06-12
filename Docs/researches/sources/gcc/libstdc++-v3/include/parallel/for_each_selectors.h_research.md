# Research: sources/gcc/libstdc++-v3/include/parallel/for_each_selectors.h

## Purpose
This header packages per-element operations and reduction helpers for embarrassingly parallel algorithms. It decouples scheduling from the semantics of `for_each`, `generate`, `fill`, `transform`, `replace`, `count`, `accumulate`, `inner_product`, and min/max-style reductions.

## Important APIs/data structures
- Base selector state: `__generic_for_each_selector<_It>` with `_M_finish_iterator`
- Element selectors:
  - `__for_each_selector`
  - `__generate_selector`
  - `__fill_selector`
  - `__transform1_selector`
  - `__transform2_selector`
  - `__replace_selector`
  - `__replace_if_selector`
  - `__count_selector`
  - `__count_if_selector`
  - `__accumulate_selector`
  - `__inner_product_selector`
  - `__identity_selector`
  - `__adjacent_difference_selector`
- Reduction helpers:
  - `_Nothing`
  - `_DummyReduct`
  - `__min_element_reduct`
  - `__max_element_reduct`
  - `__accumulate_binop_reduct`

## Control flow
- Each selector implements `operator()` to process one logical element or iterator tuple.
- Stateful selectors such as `__replace_selector` and `__inner_product_selector` capture replacement values or secondary range starts.
- Reduction functors combine per-thread partial results after backend execution.

## Dependencies
- `parallel/basic_iterator.h`

## Integration points
- Designed to be passed into `__for_each_template_random_access` in `for_each.h` and its backend implementations.
- Uses iterator pair/triple wrappers from `iterator.h` for transform and adjacent-difference style operations.

## Risks
- Selector correctness depends on iterator wrapper shape; e.g. `__transform2_selector` assumes `_M_first/_M_second/_M_third` fields from `_IteratorTriple`.
- There is naming inconsistency across backends: some backends write `_M_finish_iterator`, while `omp_loop_static.h` writes `finish_iterator`, which can break selectors relying on the base field name.

## Test/build signals
- Good compile-time signal through diverse template instantiations.
- Behavioral assurance requires algorithm-level tests, especially for transform and reduction selectors using custom iterator wrappers.
