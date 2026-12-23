# AGENTS.md

## Testing

- Prefer e2e: tests prove the built thing works (real binary/app/user flows), not that functions match expectations.
- Delete tests whose scope duplicates e2e or each other.
- Unit tests only for what e2e cannot reasonably cover (pure algorithms, edge parsing); state why.
- Expect total LOC to shrink when refactoring tests.
