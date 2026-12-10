# Sunrise Hospital · 48-Hour AI Challenge

An MBA Healthcare Management assignment for the Prompt Engineering, AI & ML course at Chitkara Business School. The case asks a management trainee at a fictional 250-bed hospital in Ludhiana to answer two board questions: where can staff use AI reliably, and should the hospital invest ₹1.5 crore in a ten-machine dialysis unit?

## Assignment files

| File | What to look for |
| --- | --- |
| [AI diary and financial model](Sunrise_AI_Diary.xlsx) | Open **AI Diary** for the prompts and scores, **Evidence** for the source checks, and **Dialysis model** to test price and occupancy assumptions. |
| [One-page note to the CEO](Sunrise_CEO_Note.pdf) | Read the recommendation, two examples of useful AI assistance, and two errors or unsupported claims caught during review. |

## What the four missions found

1. **Check dialysis research.** Both studies cited by ChatGPT and Gemini exist. Gemini gave provisional publication details for a study published online in 2024 and assigned to a 2025 journal issue. The diary links the final record. The Claude run was not performed, so the comparison covers two tools.
2. **Write a bilingual patient letter.** Gemini’s one-line prompt produced no usable letter. Specifying the role, audience, format and clinical limits produced English and Hindi reminders that directed patients to their anaesthesia team for individual instructions. Review flagged one sentence implying surgery would stay on schedule.
3. **Route ten patient complaints.** Gemini matched the reference labels on **9/10** complaints without examples and **10/10** on the completed retry with three examples. Complaint 9 concerned a seven-hour discharge delay during cashless approval. Its primary label was *Waiting time*. One example closely resembled this complaint, so the result applies to this exercise.
4. **Evaluate the dialysis unit.** The workbook checks operating profit, break-even volume and simple payback. It also examines how nearby free dialysis and the amount collected per covered session could affect the investment decision.

## Dialysis decision

At the case price of ₹2,500, each session contributes ₹1,375 towards monthly fixed costs of ₹6 lakh. The unit needs **437 completed sessions per month** to cover operating costs.

| Monthly measure | 70% occupancy | 55% occupancy |
| --- | ---: | ---: |
| Sessions out of 780 available | 546 | 429 |
| Revenue | ₹13,65,000 | ₹10,72,500 |
| Operating profit / (loss) | ₹1,50,750 | (₹10,125) |
| Simple payback at constant volume | 8.3 years | No payback |

**Verdict — go with conditions.** Verify local referrals, available slots at the nearby district hospital, and the amount Sunrise could collect under each payer arrangement before committing funds. If 55% occupancy is the credible forecast at ₹2,500 per session, the recommendation becomes **no-go on the current terms**.

The hospital, complaints and financial inputs are fictional. The source checks and observed AI responses are documented in the workbook. The CEO note discloses that ChatGPT drafted it.
