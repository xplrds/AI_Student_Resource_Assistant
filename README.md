# AI_Student_Resource_Assistant

## Problem
Students may have difficulty locating school resources that would help them with the problem they have. The failure point is that they do not know what resources there are to help them.

## AI Capability
Labs 1 and 2 address the failure point because the AI will be able to extract the information from the student's prompt and generate text to give them information on the school's resources that they need.

## Workflow
The students prompt on what they need help with goes into the AI. The AI extracts the content and find the department that matches what the student needs. Then it generates a draft to the student, which the student can act on by going to the correct department to get the help they need.

## Edge Case Test
One edge case is when a student submits a vague request without enough information about their problem. The AI may recommend the wrong department based on limited information. To address this issue, we propose having the AI ask for more information or send the request for human review instead of making assumptions.

## Oversight and Tradeoff
Human review is needed when a student's request is unclear, urgent, or related to personal well-being. Using AI can save time and help students locate school resources more easily. The tradeoff is that AI may misunderstand the student's request and recommend the wrong department. Human review can reduce these errors but may increase the time needed to respond to students.
