Resolving a conflict now resolves as far as merging can. A conflict could
resolve further after a resolution cancelled some of its sides, so resolving
it again changed it, and failed a debug assertion.
